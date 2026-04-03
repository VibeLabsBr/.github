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
studiosnap-app          → app mobile (React Native + Expo)
       ↓ HTTP
studiosnap-api          → gateway/fachada (authn, roteamento, rate limit)
   ↙        ↘       ↘
studiosnap-customer  studiosnap-media  studiosnap-ai
(auth, planos)       (upload, assets)  (pipelines IA)
       ↓
   agent-studio        → motor de orquestração de agentes IA (FastAPI + Telegram)
```

**studiosnap-admin** consome `studiosnap-api` com credenciais de admin.
**studiosnap-billing** recebe webhooks de pagamento e notifica `studiosnap-customer`.
**studiosnap-marketplace** integra com APIs externas (Shopee, ML) e alimenta dados de produto.

---

## Stack por Serviço

| Repo | Stack | Status |
|------|-------|--------|
| studiosnap-app | React Native, Expo 54, TypeScript, Zustand | scaffold mockado |
| studiosnap-api | Python, FastAPI | a definir |
| studiosnap-customer | Python, FastAPI, PostgreSQL | a definir |
| studiosnap-media | Python, FastAPI, Cloudflare R2 | a definir |
| studiosnap-ai | Python, FastAPI, adaptadores IA | a definir |
| studiosnap-admin | React/Next.js | a definir |
| studiosnap-billing | Python, FastAPI | previsto |
| studiosnap-marketplace | Python, FastAPI | previsto |
| agent-studio | Python 3.12, FastAPI, SQLAlchemy async | produção |

---

## Infraestrutura Compartilhada

- **VM Oracle Cloud:** 144.22.239.85 — Docker + Caddy, já em uso pelo agent-studio
- **Storage:** Cloudflare R2 (bucket por serviço)
- **Auth:** JWT Bearer token propagado pelos serviços
- **DNS:** domínio base `studiosnap.com.br` (a confirmar), `rafs.online` em uso pelo agent-studio

---

## Decisões de Contexto

- Backend em Python/FastAPI para consistência com agent-studio
- Cada serviço tem seu próprio repo e pode ser deployado independentemente
- `studiosnap-api` é a única porta de entrada do app mobile
- Comunicação interna entre serviços via HTTP (sem message broker por ora)
- Autenticação centralizada no `studiosnap-customer`, validada via JWT no `studiosnap-api`

---

## Time e Ferramentas

- 2 devs humanos trabalhando em conjunto
- Ferramentas de IA em uso: Claude Code, OpenAI Codex, Antigravity
- Cada repo tem `AGENTS.md` (universal), `CLAUDE.md` (Claude-específico)
- Convenção: `AGENTS.md` é a fonte de verdade; wrappers de agente apontam pra ele
- Quando fontes conflitam: código > AGENTS.md > README > histórico

---

## Glossário Org-Wide

- **Seller:** usuário final do StudioSnap
- **Pipeline:** sequência de operações de IA sobre uma imagem ou texto
- **Turbinar:** feature de melhoria de imagem
- **Copy Boost:** feature de geração de texto de conversão
- **Org:** tenant root nos serviços multi-tenant (herdado do agent-studio)
- **Asset:** arquivo de mídia (input ou output de pipeline)
- **Plan:** plano de assinatura do seller (free, paid)

---

## Onde Buscar Mais Contexto

| Tópico | Onde |
|--------|------|
| App mobile detalhado | `studiosnap-app/AGENTS.md` |
| Gateway/API | `studiosnap-api/AGENTS.md` |
| Auth e planos | `studiosnap-customer/AGENTS.md` |
| Pipelines de IA | `studiosnap-ai/AGENTS.md` |
| Motor de agentes | `agent-studio/AGENTS.md` |
| Deploy da VM | `agent-studio/SETUP.md` |
