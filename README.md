# Helpy: Assistente de Estudos com IA

Assistente para navegador que lê questões de múltipla escolha em plataformas EAD e usa modelos de linguagem para explicar o conceito cobrado, dar uma dica de raciocínio e analisar cada alternativa.

Projeto pessoal, criado para resolver uma necessidade minha na faculdade: disciplinas fora da minha área (biologia, português etc.) com centenas de questões por semestre. Este repositório documenta a arquitetura e as decisões técnicas; o código-fonte é privado e pode ser apresentado em uma conversa técnica.

---

## Visão Geral

O Helpy tem duas partes:

- **Client:** userscript (Tampermonkey) que detecta a questão no DOM da página, extrai enunciado, alternativas, fórmulas e imagens e exibe a análise numa janela sobreposta.
- **Backend:** API serverless em Node.js (Vercel) que autentica o usuário, escolhe o modelo, adapta a requisição para cada provedor de IA e devolve uma resposta estruturada.

---

## Arquitetura

```
┌──────────────────────────────────────────────────────────────┐
│                          NAVEGADOR                           │
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────────┐   │
│  │  Detecção da │───▶│  Extração de │───▶│  Exibição da  │   │
│  │  questão DOM │    │  conteúdo    │    │  análise      │   │
│  └──────────────┘    └──────┬───────┘    └───────────────┘   │
│                             │                                │
│         Tampermonkey        │  GM_xmlhttpRequest             │
└─────────────────────────────┼────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                      BACKEND (Vercel)                        │
│                                                              │
│   ┌────────────┐   ┌────────────────┐   ┌────────────────┐   │
│   │ /validate  │   │      /ai       │   │     /keys      │   │
│   │ auth (JWT) │   │  proxy de IA   │   │ chaves do user │   │
│   └─────┬──────┘   └───────┬────────┘   └───────┬────────┘   │
│         │                  │                    │            │
│         │      ┌───────────┴───────────┐        │            │
│         │      │ roteamento + retry    │        │            │
│         │      └─┬──────┬──────┬──────┬┘        │            │
│         │        ▼      ▼      ▼      ▼         │            │
│         │      Groq  OpenAI Anthropic Gemini    │            │
└─────────┼───────────────────────────────────────┼────────────┘
          │                                       │
          ▼                                       ▼
┌──────────────────────────────────────────────────────────────┐
│               Supabase (PostgreSQL + RLS)                    │
│               usuários · chaves de API · logs de uso         │
└──────────────────────────────────────────────────────────────┘
```

---

## Stack

| Camada | Tecnologia | Por quê |
|--------|-----------|---------|
| Client | JavaScript (Tampermonkey) | Acesso direto ao DOM da página, sem instalar extensão própria |
| Backend | Node.js (Vercel Functions) | Serverless, deploy automático a partir do Git |
| Banco de dados | Supabase (PostgreSQL) | Row Level Security nativo e API pronta |
| IA | Groq, OpenAI, Anthropic, Gemini | Modelos diferentes por tipo de questão e redundância entre provedores |

---

## Decisões Técnicas

### Roteamento de modelos por tipo de conteúdo

O client lê o breadcrumb da página para identificar a disciplina e verifica se a questão tem imagens:

- **Exatas** (cálculo, álgebra, estatística): Qwen 3 32B, um modelo de raciocínio, com Chain of Thought.
- **Questões com imagem:** Llama 4 Scout, modelo multimodal com visão.
- **Demais:** Llama 3.3 70B, rápido e bom em texto.

O backend converte as mensagens para o formato de cada provedor (estilo OpenAI para Groq/OpenAI, blocos `image`/`source` para Anthropic, `inlineData` para Gemini) e injeta o system prompt adequado (genérico ou matemático).

### Resposta estruturada

O modelo responde em JSON com campos fixos: conceito cobrado, dica, explicação, nível de confiança e análise de cada alternativa. Quando o modelo não devolve um JSON válido, um parser de fallback com regex recupera os campos, para a interface nunca quebrar.

### Autenticação: JWT stateless

O usuário se autentica em `/validate`, que devolve um token assinado (HMAC-SHA256) com validade de 2 horas. O client renova o token automaticamente quando ele expira.

**Por que JWT e não sessão?** Funções serverless não mantêm estado entre chamadas, então não há onde guardar sessão em memória. Um token assinado resolve isso sem consultar o banco a cada requisição.

### Resiliência a rate limit

Quando um provedor responde 429 (rate limit), a chave entra em cooldown e o backend tenta novamente com outra rota antes de devolver erro. Erros internos dos provedores são tratados no servidor e nunca chegam crus ao usuário.

### Criptografia: AES-256-GCM para chaves de API

O usuário pode conectar a própria chave de OpenAI, Anthropic ou Gemini. Essas chaves são criptografadas com AES-256-GCM antes de ir para o banco, com IV e auth tag próprios. A chave mestra fica só em variável de ambiente.

**Por que GCM e não CBC?** GCM já garante integridade (AEAD); CBC precisaria de um HMAC separado.

### Rate limiting em duas camadas

- **Por IP no `/validate`:** limita tentativas de autenticação e bloqueia temporariamente após o limite.
- **Por usuário no `/ai`:** limite diário de requisições com janela deslizante.

### Banco com Row Level Security

Todas as tabelas têm RLS com negação total para o papel `anon`. Só o backend, com `service_role`, acessa os dados.

---

## Pipeline de Processamento

```
Questão detectada no DOM
        │
        ├─ Extrai enunciado (texto + MathJax/LaTeX)
        ├─ Extrai alternativas
        └─ Extrai imagens relevantes
                │
                ▼
        Classifica a disciplina
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
     Exatas   Imagem   Texto
     Qwen 3   Llama 4  Llama 3.3
     + CoT    Vision
        └───────┼───────┘
                ▼
        Backend adapta a requisição ao provedor
                │
                ▼
        Resposta em JSON (com fallback de parsing)
                │
                ▼
        Exibição: conceito, dica, explicação,
        confiança e análise das alternativas
```

---

## Segurança

| Camada | Medida |
|--------|--------|
| Autenticação | JWT com expiração de 2h e renovação automática |
| Chaves de API | AES-256-GCM, chave mestra em variável de ambiente |
| Rate limiting | Por IP (autenticação) e por usuário (uso diário) |
| Banco de dados | RLS com negação total para acesso anônimo |
| Client | Escape de HTML no conteúdo vindo da IA (prevenção de XSS) |
| Payload | Limite de 5 MB por requisição e de 5 imagens por questão |
| Privacidade | IP guardado apenas como hash SHA-256 truncado |

---

## O que aprendi

- **Escolher o modelo certo para cada tarefa.** Um modelo só não resolvia tudo: o de texto errava contas, e o de raciocínio era lento demais para questões simples. Rotear por tipo de questão melhorou a qualidade e o tempo de resposta.
- **Saída estruturada exige plano B.** Pedir JSON ao modelo funciona na maioria das vezes, mas não sempre. O parser de fallback foi o que deixou a ferramenta confiável no uso diário.
- **Cada provedor tem seu formato.** Integrar quatro APIs me fez criar uma camada de normalização, em vez de espalhar `if` pelo código.
- **Serverless muda a forma de pensar autenticação.** Sem estado entre chamadas, precisei de tokens assinados e de cuidado com limites de uso.
- **Segurança desde o início.** Guardar chaves de API de usuários me obrigou a estudar criptografia autenticada, RLS e rate limiting na prática.
- **Prompt é design de produto.** A ordem das informações na resposta (conceito, dica, explicação) muda como a pessoa usa a ferramenta, e eu ajustei isso várias vezes conforme o uso.

---

## Contato

**Lucas Bertani Carneiro**
lucasbertanicarneiro@gmail.com · [LinkedIn](https://linkedin.com/in/lucas-bertani-carneiro)
