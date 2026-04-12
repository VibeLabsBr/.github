# PROJECT_CONTEXT

## 1. Objetivo do repositório

Centralizar contexto organizacional da VibeLabsBr para humanos e agentes. Este repo não contém produto executável; ele define visão org-wide, regras de colaboração e onboarding institucional.

## 2. Stack e tecnologias principais

- Markdown
- Documentação organizacional
- Convenções de branch, commit e PR

## 3. Estrutura de pastas relevante

- `AGENTS.md`: contexto org-wide do produto e da arquitetura
- `CONTRIBUTING.md`: regras de colaboração, branches e commits
- `profile/README.md`: apresentação pública/perfil com mapa público dos repos StudioSnap

## 4. Pontos de entrada e fluxo principal

Fluxo recomendado:

- ler `AGENTS.md` para entender o produto StudioSnap e a arquitetura macro
- ler `CONTRIBUTING.md` antes de propor fluxo de trabalho, branch, commit ou decisão de documentação

## 5. Onde mexer para cada tipo de tarefa

- contexto organizacional e arquitetura macro: `AGENTS.md`
- regras de branch/commit/PR: `CONTRIBUTING.md`
- apresentação pública da organização: `profile/README.md`

## 6. Arquivos que devem ser lidos primeiro

- `AGENTS.md`
- `CONTRIBUTING.md`
- `profile/README.md`

## 7. Como rodar, testar, lintar e buildar

Não se aplica. É um repositório de documentação.

## 8. Convenções e padrões do projeto

- `AGENTS.md` é a referência org-wide antes dos repos individuais
- decisões arquiteturais significativas devem ser refletidas nos repos afetados
- convenções de branch: `main`, `dev`, `feat/*`, `fix/*`, `chore/*`
- commits usam formato `tipo(escopo): mensagem`
- `profile/README.md` confirma o portfólio público de repos do ecossistema, incluindo repos que não estão nesta workspace local

## 9. Riscos e armadilhas conhecidas

- como este repo é transversal, instruções daqui podem ficar defasadas em relação ao código real dos repos de produto
- quando houver conflito, validar sempre no repositório de implementação

## 10. Regras para agentes

- começar por este arquivo antes de explorar o código
- ler primeiro os arquivos listados em “Arquivos que devem ser lidos primeiro”
- evitar scan completo se a tarefa já estiver localizada
- validar alterações com os comandos nativos do repo quando houver; aqui normalmente não há comandos de validação
- usar este repo como contexto organizacional, não como fonte final sobre implementação

## 11. Lacunas a confirmar

- não foi verificado se existe automação adicional de docs ou templates além dos arquivos lidos
- o mapa público cita `studiosnap-ai`, `studiosnap-billing` e `studiosnap-marketplace`, mas esses repos não estão presentes nesta workspace
