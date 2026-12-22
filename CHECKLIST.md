# Checklist: jogo de arcade (rascunho de 22/12/2026)

## Antes de decidir
- [ ] Rebuscar o jogo no GitHub (nome em inglês, japonês, sigla, "native port") e registrar com data
- [ ] Identificar a placa e a CPU (ficha do jogo no MAME)
- [ ] Escolher o framework da mesma placa e ler a licença
- [ ] Ter o ROM set do próprio dump

## Etapa 1 (só leitura)
- [ ] Criar a pasta do projeto com nome genérico (`../arcade-title-a/`)
- [ ] Colar o `PROMPT.md` preenchido
- [ ] Comparar com um port já feito na mesma placa
- [ ] `docs/PLANO.md`, `FEASIBILITY.md`, `DEVLOG.md`, `ISSUES.md` criados; aprovação do usuário

## Depois (a definir com o primeiro projeto)
- [ ] Primeiro build; critério de pronto por fases (boot, attract mode, primeira luta ou fase, X minutos sem crash)
- [ ] Conferir o timing contra o MAME no mesmo trecho
- [ ] Levar as lições gerais para `docs/` deste boilerplate
