# 08. Lacunas: o que este boilerplate ainda não sabe

Revisado em 22/12/2026. Ordem: do que mais pode atrapalhar o primeiro projeto ao que menos pode.

## Abertas
1. **Nenhum port foi testado aqui.** Rodar ao menos o CPS-2 Recomp e o sf3comp na 4700S (Windows) e anotar tempo de quadro, latência e uso de CPU.
2. **Desempenho em portáteis:** nenhuma fonte publica fps de CPS-2 Recomp, sf3comp ou VF4 em portátil. Os números que existem (heldgames) são de outros ports e de poucos testadores.
3. **Vulkan nos portáteis Linux de entrada** (H700 / RK3326, Mali-G31/G32): driver incerto; o CPS-2 Recomp pede Vulkan. Falta saber se há caminho GLES.
4. **Como montar um framework para uma placa nova** (ex.: Psikyo para Daraku Tenshi, Taito para Puzzle Bobble): o `docs/ADDING_A_GAME.md` e o `TOOLKIT.md` do CPS-2 Recomp e o `arcade-decomp` do cheviman ainda não foram lidos.
5. **Licenças para derivar:** GPL-3.0 (tmcleroy, sunkpoet) obriga a abrir o derivado; MIT (VF4, ReBuriki); outros sem licença declarada (neogeorecomp, cheviman: conferir antes de copiar código).
6. **Docs de timing e latência** do CPS-2 Recomp (`TIMING.md`, `LATENCY.md`, `ACCURACY.md`) não lidos por inteiro: são o melhor material sobre como medir contra a placa real.
7. **Origem dos ports do OldBits:** hipótese de adaptação de projetos públicos, sem confirmação (`referencia/hub-ports-arm-fechado.md`).
8. **Popularidade real no Fightcade:** sem ranking público; o "interesse" do `02` é avaliação, não estatística.

## Preenchidas nesta revisão
- ~~Ferramentas e fontes por placa~~: `03-ferramentas-e-fontes.md`.
- ~~Problemas conhecidos~~: `05-problemas-conhecidos.md`.
- ~~Desempenho na máquina modesta e caminhos para portáteis~~: `04-desempenho.md`.
- ~~Quem faz recomp de arcade~~: `06-perfis.md`.
- ~~O sunkpoet neogeo-recomp é recomp de verdade?~~: ainda interpreta o 68000 (correção no `01`).
- ~~Os itens do top 10 têm port com outro nome?~~: MK II/UMK3 e TMNT têm; correção e substitutos no `02`.
