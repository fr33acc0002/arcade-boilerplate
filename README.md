# arcade-boilerplate: conhecimento e modelo para recompilação estática de jogos de arcade

Criado em 22/12/2026, análogo ao `../ps1-boilerplate/` e ao `../x360-boilerplate/`. **Fase de pesquisa: nada foi instalado, compilado nem testado.** Patches, scripts e template entram quando houver um primeiro projeto.

## Por onde começar
0. **`CLAUDE.md`**: regras para trabalhar aqui.
1. **`docs/01-cenario.md`**: o estado do recomp de arcade, placa por placa.
2. **`docs/02-candidatos-por-interesse.md`**: dez jogos com interesse e sem recomp.
3. **`docs/03` a `06`**: ferramentas, desempenho, problemas conhecidos e perfis.
4. **`PROMPT.md`** (rascunho) e **`CHECKLIST.md`**: etapa 1 de um jogo novo.

## Estrutura
| Pasta / arquivo | Conteúdo |
|---|---|
| `docs/README.md` | índice de `docs/` |
| `docs/01-cenario.md` | cenário por placa (CPS-1/2, CPS-3, Neo Geo, Naomi, HNG64, Model 2/3, Midway) |
| `docs/02-candidatos-por-interesse.md` | dez jogos com interesse e sem recomp, e o que saiu da lista |
| `docs/03-ferramentas-e-fontes.md` | recomp e decomp; frameworks por placa, licenças, requisitos, fontes |
| `docs/04-desempenho.md` | máquina modesta e portáteis chineses |
| `docs/05-problemas-conhecidos.md` | problemas e soluções, recursos de depuração |
| `docs/06-perfis.md` | perfis responsáveis pelos recomps e suas técnicas |
| `docs/08-lacunas.md` | o que ainda não se sabe |
| `docs/referencia/hub-ports-arm-fechado.md` | OldBits Hub: o que é e de onde vêm os ports |
| `docs/notas/` | **local, fora do git**: notas pessoais |

## Pesquisa anterior (na raiz de `recomp/`, não movida)
- `../arcade-recomp-lacunas.md`: lacunas por prioridade, comparação com o perfil do usuário, atualização de 22/12.
- `../arcade-recomp-pesquisa-bruta.md`: todos os resultados das buscas de 17/12 (43 grupos de jogos, toolkits).
- `../prompt-arcade.md`: o prompt usado nessa pesquisa.

## Diferença principal para PS1 e Xbox 360
Não existe uma ferramenta única: **o recomp é por placa** (cada uma com sua CPU e seu vídeo). As CPUs são simples (68000, SH-2), e os ports maduros reimplementam o vídeo e o som em vez de emular os chips. O difícil é o timing exato (jogos de luta competitivos) e o netcode.

Nada aqui contém ROMs. Uso pessoal e não comercial.
