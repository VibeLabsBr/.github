# CONTRIBUTING — VibeLabsBr

Guia de trabalho para os dois devs e agentes de IA da org.

---

## Fluxo de Branches

```
main        → estável, deployável
dev         → integração contínua entre os dois devs
feat/*      → feature nova
fix/*       → correção de bug
chore/*     → infra, docs, config
```

- Nunca commitar direto na `main`
- PRs para `main` passam por review do outro dev (ou do agente, quando em pair-programming com IA)
- `dev` pode ser mergeada com menos cerimônia

---

## Commits

Formato: `tipo(escopo): mensagem curta`

```
feat(auth): adiciona login com JWT
fix(media): corrige upload de PNG com transparência
chore(docs): atualiza AGENTS.md com novos endpoints
refactor(api): extrai middleware de rate limit
```

Tipos: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`

---

## Pull Requests

- Título claro e curto (< 70 chars)
- Descrição: o que muda + por que + como testar
- Linkar issue ou contexto quando relevante
- PRs de agentes de IA devem indicar qual ferramenta gerou (`Co-Authored-By` ou nota no corpo)

---

## Documentação de Contexto (para agentes)

Ao criar ou alterar uma decisão de arquitetura significativa:
1. Registrar em `ai/decisions/NNNN-titulo.md` no repo afetado
2. Atualizar `AGENTS.md` se mudar escopo, stack ou contratos
3. Não duplicar em `README.md` — ele é para humanos fazerem onboarding rápido

---

## Regras para Agentes de IA

- Ler `AGENTS.md` do repo antes de qualquer mudança
- Ler `ai/context/` para entender arquitetura antes de propor código
- Consultar `ai/decisions/` antes de propor uma mudança que pode já ter sido decidida
- Marcar dúvidas com `Validar` em vez de assumir
- Não commitar direto na `main`
- Preservar arquivos existentes antes de reshapear
- Preferir wrappers curtos em arquivos de agente específico; contexto compartilhado fica em `AGENTS.md`
