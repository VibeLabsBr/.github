# AGENTS.md — VibeLabsBr Org Context

Este arquivo é o ponto de entrada org-wide para agentes de IA (Claude, Codex, Antigravity e similares).
Leia isto antes de qualquer repo individual. Cada repo tem seu próprio `AGENTS.md` com contexto específico.

---

## O que é a VibeLabsBr

Empresa de produto digital focada em ferramentas de IA para sellers de marketplace brasileiro.
Produto atual: **StudioSnap**.

---

## StudioSnap — Visão Geral

StudioSnap ajuda sellers do Shopee, Mercado Livre e outros a:
1. **Turbinar imagens** de produto com IA (remoção de fundo, composição profissional)
2. **Gerar copy** de conversão para título, descrição e anúncio

Usuário-alvo: seller independente ou de pequeno porte, sem equipe de marketing.

---

## Arquitetura dos Serviços

```
studiosnap-app              → app mobile (React Native + Expo)
       ↓ /api/v1/app/*
studiosnap-api              → fachada orientada ao produto (auth, sessions, jobs, uploads)
   ↙          ↘         ↘
studiosnap-customer   studiosnap-media   studiosnap-ai
(auth, planos, uso)   (upload, assets)   (pipelines IA)
                                              ↓ reusa
                                         agent-studio (engine, adapters, storage)
```

**studiosnap-admin** consome `studiosnap-api` com credenciais de admin.
**studiosnap-billing** recebe webhooks de pagamento e notifica `studiosnap-customer`.
**studiosnap-marketplace** integra APIs externas (Shopee, ML) e alimenta dados de produto.

---

## Entidades Centrais do Produto

| Entidade | Descrição |
|----------|-----------|
| `User` | Seller autenticado, com dados da loja (`store_name`, `store_marketplace`) |
| `Plan` | Plano de assinatura com `image_limit` e `copy_limit` mensais |
| `Usage` | Consumo atual do seller no ciclo (imagens + copies usados/limite) |
| `Asset` | Arquivo de mídia (imagem original ou processada) com metadados |
| `Session` | Unidade principal de trabalho — image ou copy, com input/output/job |
| `Job` | Execução assíncrona de um pipeline de IA, com status e polling |
| `CopyResult` | Resultado estruturado do copy boost (título, descrição, atributos) |

`Session` é a entidade central que abastece histórico e telas de resultado no app.

---

## Contrato de API (fachada do app)

Base path: `POST /api/v1/app/`
Auth: `Authorization: Bearer <access_token>` (JWT gerado pelo `studiosnap-customer`)

Referência completa: `docs/mvp-api-contract.md`

Rotas principais:
- `POST /auth/login`, `/auth/refresh`, `/auth/logout`
- `GET /me`, `/plans`, `/usage`
- `POST /uploads` → retorna presigned URL para upload direto ao storage
- `POST /sessions/image` → cria session + dispara job de enhance
- `POST /sessions/copy` → cria session + dispara job de copy boost
- `GET /sessions`, `GET /sessions/{id}`
- `GET /jobs/{id}` → polling de status do processamento

---

## Fases do MVP (workmap em `docs/studiosnap-workmap.md`)

| Fase | Objetivo | Status |
|------|----------|--------|
| 0 — Alinhamento | Fechar contrato MVP, mapa de reuso do agent-studio | ✅ documentado |
| 1 — App sem mock | `services/api.ts`, `types/`, auth persistida | pendente |
| 2 — Customer baseline | login, JWT, perfil, planos, limites | ✅ scaffold completo |
| 2.5 — API Sprint 2 | fachada auth+me+plans+usage funcionando | ✅ implementado |
| 3 — Media baseline | upload, presigned URL, metadados, storage | pendente |
| 4 — AI baseline | reuso do agent-studio, jobs de imagem e copy | pendente |
| 5 — App API completa | sessions, jobs, composição | pendente |

---

## Decisão Chave: agent-studio vs studiosnap-ai

`agent-studio` **não** é o backend direto do app StudioSnap.
- Auth atual do agent-studio é via OTP/Telegram — inadequada para app mobile
- Domínio atual (`agents`, `executions`, `providers`) não representa `session`, `plan`, `customer`

O que reaproveitar do `agent-studio` para o `studiosnap-ai`:
- Engine de execução e roteamento de providers
- Modelos e persistência de `Execution` e `Asset`
- Camada de storage local/R2
- Estrutura FastAPI, Alembic, padrões de organização

O que **não** trazer como contrato do produto:
- Auth OTP via Telegram
- Naming externo centrado em `agents/executions/providers`
- Rotas atuais do agent-studio expostas diretamente ao app

---

## Stack por Serviço

| Repo | Stack | Status |
|------|-------|--------|
| studiosnap-app | React Native, Expo 54, TypeScript, Zustand | scaffold mockado |
| studiosnap-api | Python 3.12, FastAPI, httpx (porta 8011) | ✅ auth+me+plans+usage |
| studiosnap-customer | Python 3.12, FastAPI, SQLAlchemy async, PostgreSQL (porta 8010) | ✅ scaffold completo |
| studiosnap-media | Python, FastAPI, Cloudflare R2 | a implementar |
| studiosnap-ai | Python, FastAPI, reusa agent-studio | a implementar |
| studiosnap-admin | React/Next.js | previsto |
| studiosnap-billing | Python, FastAPI | previsto |
| studiosnap-marketplace | Python, FastAPI | previsto |
| agent-studio | Python 3.12, FastAPI, SQLAlchemy async | produção |

---

## Infraestrutura

- **VM Oracle Cloud:** 144.22.239.85 — Docker + Caddy, agent-studio em produção
- **Postgres local:** `infra/local/docker-compose.yml` (porta 5432, user/db: `studiosnap`)
- **Storage:** Cloudflare R2 (bucket por serviço)
- **DNS:** `rafs.online` em uso pelo agent-studio

---

## Time e Ferramentas

- 2 devs: Rafs + parceiro (Loelmo)
- Ferramentas de IA em uso: Claude Code, OpenAI Codex, Antigravity
- `AGENTS.md` é a fonte de verdade universal; wrappers de agente apontam pra ele
- Quando fontes conflitam: código > `AGENTS.md` > `ai/context/` > `README.md` > histórico

---

## Referências Chave

| Tópico | Onde |
|--------|------|
| Workmap e fases do MVP | `docs/studiosnap-workmap.md` |
| Contrato completo da API | `docs/mvp-api-contract.md` |
| Infra local (Postgres) | `infra/local/docker-compose.yml` |
| App mobile detalhado | `studiosnap-app/AGENTS.md` |
| Fachada da API | `studiosnap-api/AGENTS.md` |
| Auth e planos | `studiosnap-customer/AGENTS.md` |
| Pipelines de IA | `studiosnap-ai/AGENTS.md` |
| Motor de agentes (reuso) | `agent-studio/AGENTS.md` |
| Deploy da VM | `agent-studio/SETUP.md` |

---

## Glossário Org-Wide

- **Seller:** usuário final do StudioSnap
- **Session:** unidade de trabalho do seller (turbinar imagem ou gerar copy)
- **Job:** execução assíncrona de um pipeline de IA
- **Pipeline:** sequência de operações de IA sobre uma imagem ou texto
- **Turbinar:** feature de melhoria de imagem
- **Copy Boost:** feature de geração de texto de conversão
- **Asset:** arquivo de mídia (input ou output de pipeline)
- **Plan:** plano de assinatura do seller com limites mensais
- **Org:** tenant root nos serviços multi-tenant (herdado do agent-studio)
