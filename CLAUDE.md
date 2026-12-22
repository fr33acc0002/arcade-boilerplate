# CLAUDE.md (arcade-boilerplate)

Este arquivo orienta o Claude Code quando trabalha **dentro de `arcade-boilerplate/`**. Complementa `../CLAUDE.md` (regras do usuário). Responder em português.

## O que é esta pasta
Base de conhecimento para recompilação estática de jogos de arcade, análoga ao `../ps1-boilerplate/` e ao `../x360-boilerplate/`. Criada em 22/12/2026, **em fase de pesquisa**: nada foi instalado nem testado. **Não é um projeto de jogo.** Um projeto novo fica fora daqui, com nome genérico (`../arcade-title-a/`).

- `README.md`: índice. `PROMPT.md`: rascunho do prompt de etapa 1. `CHECKLIST.md`: passo a passo.
- `docs/`: `01-cenario.md` (cenário por placa) e `02-candidatos-por-interesse.md` (jogos com interesse e sem recomp), registros na íntegra de 22/12/2026 (mudanças só como nota de correção no fim); `03` ferramentas e fontes, `04` desempenho, `05` problemas conhecidos, `06` perfis, `08` lacunas; `referencia/` e `notas/` (pessoal, fora do git). Índice em `docs/README.md`.
- A pesquisa anterior continua na raiz: `../arcade-recomp-lacunas.md` e `../arcade-recomp-pesquisa-bruta.md`.

## Regras
- **Antes de começar um jogo, rebuscar** no GitHub com **"recomp", "decomp" e "port"** (nome em inglês, japonês, sigla): a cena muda em dias, e decompilações não aparecem buscando só "recomp". Registrar o resultado com data.
- **"Tem recomp" é alegação até testar.** Muitos repositórios têm 0 a 5 estrelas e um único autor publicou ~190; tratar como não verificado.
- **Nada de ROMs** em docs, git ou serviços externos; o Claude não baixa ROMs nem BIOS. Só nomes de ROM sets e metadados.
- **Nomes sem marca registrada** em arquivos e pastas novos (`arcade-title-a/`, `bugfix-<causa>.md`).
- **Regra de fases:** primeiro o jogo fiel (timing da placa original), depois melhorias opcionais e desligadas por padrão.
- **Toda afirmação de desempenho ou de timing precisa de número medido** e da origem; o resto fica marcado "não testado".
- **Partir de um framework existente da mesma placa** (CPS-2 Recomp, neogeorecomp, sf3comp) em vez de começar do zero; ver a licença de cada um (GPL-3.0, PolyForm etc.).
- **Notas pessoais em `docs/notas/`**, fora do git. Não commitar nem dar push sem pedido. Não usar `/ship` nem `/steward`.
- Processos longos em segundo plano: status ao usuário a cada 3 minutos com o Monitor. Cada bug de um projeto vira `docs/bugfix-<causa>.md`.
