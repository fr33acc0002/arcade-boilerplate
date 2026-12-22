# 03. Ferramentas e fontes (arcade)

Levantamento de 22/12/2026, lido nos READMEs e na API do GitHub. **Nada foi instalado nem testado.** Estrelas e datas são do dia.

## Dois caminhos: recomp e decomp
| Caminho | O que é | Exemplos |
|---|---|---|
| **Recompilação estática** | o código da CPU é traduzido automaticamente para C/C++ a partir do ROM set do usuário; o que a tradução não alcança cai num interpretador | CPS-2 Recomp, sf3comp, neogeorecomp, VF4 Recomp |
| **Decompilação verificada** | o jogo vira C legível, conferido quadro a quadro contra o MAME (estado, imagem, som); o port compila esse C | ports do cheviman (TMNT, Simpsons, Sunset Riders, OutRunners, SegaSonic) |

Na prática os melhores projetos misturam: o sf3comp traduz tudo e **reescreve à mão** as partes que as melhorias tocam (luta, IA, fases, desenho, som), cada rotina conferida chamada a chamada contra o código original.

## Ferramentas e frameworks por placa
| Placa (CPU) | Projeto | Licença | Situação | Destaques técnicos |
|---|---|---|---|---|
| CPS-1 / CPS-2 (68000 + Z80) | [tmcleroy/cps2recomp](https://github.com/tmcleroy/cps2recomp) | GPL-3.0 | ★380, v2.7.0 (18/12), dezenas de jogos | velocidade e slowdown iguais aos da placa (medidos em placas reais e conferidos contra núcleos FPGA, `docs/TIMING.md`, `ACCURACY.md`); run-ahead; rollback; saída para CRT 15 kHz (224 linhas, 59,637 Hz, Switchres); shaders RetroArch; Android |
| CPS-3 (SH-2, programa cifrado) | [tmcleroy/sf3comp](https://github.com/tmcleroy/sf3comp) (kit em `cps3recomp/`) | GPL-3.0 | ★120, v0.5.0-beta.1 (17/12) | tradução + interpretador para o resto; chave de cifra calculada do próprio ROM set; vídeo e som nativos (os chips só existem como referência para os testes); timing a menos de 2% da placa em 19 fases |
| Neo Geo (68000 + Z80/YM2610) | [sp00nznet/neogeorecomp](https://github.com/sp00nznet/neogeorecomp) (`m68krecomp`) | — | ★31, v0.2.0 alfa, parado desde 28/11 | 68000→C, uma função por ponto de entrada; `--verify` reexecuta cada bloco no Musashi (Metal Slug: 14,06 milhões de blocos, 0 divergências); 59/60 testes do Musashi; som pelo ymfm; jogos: Metal Slug, Neo Drift Out |
| Neo Geo | [sunkpoet-lang/neogeo-recomp](https://github.com/sunkpoet-lang/neogeo-recomp) | GPL-3.0 | ★20 | **ainda interpreta o 68000** (a tradução é "o próximo passo"); usa o frontend do CPS-2 Recomp; KOF '95/'97/'98/2002 com decriptação; netplay GekkoNet; estado determinístico (hash por quadro) |
| Neo Geo | ports do [omegakatana92](https://github.com/omegakatana92?tab=repositories) | variada (PolyForm NC em alguns) | ~190 repositórios, ★0-11 | sobre o neogeorecomp; não verificados |
| Naomi 2 (SH-4 + ARM7/AICA) | [mr-finster/vf4-recomp](https://github.com/mr-finster/vf4-recomp) | MIT | ★34, v1.0.0-rc10 (21/12) | SH-4 recompilado **na máquina do usuário a cada partida**, conferido campo a campo contra o próprio interpretador; PowerVR2 na CPU e na GPU (Metal ou SDL GPU/Vulkan); build Linux ARM64 (Raspberry Pi 5); referência instrumentada do Flycast |
| Naomi 2 | [distilledorion-sketch/Initial D 3](https://github.com/distilledorion-sketch/initial-d-arcade-stage-3-native-sh-4-recompilation-wip-) | — | ★182, README marcado obsoleto | AOT de SH-4 sem interpretador nem JIT de reserva; sem BIOS; Vulkan; modos 90/120 Hz com a lógica em 60 |
| Hyper Neo Geo 64 (MIPS) | [QuietClubGames/ReBuriki](https://github.com/QuietClubGames/ReBuriki) + [nnnns75/samourai-64-recomp](https://github.com/nnnns75/samourai-64-recomp) | MIT | jogável (Wine no Steam Deck) | MIPS→C; hardware portado do driver `hng64` do MAME |
| Sega System 32 / Multi 32, Konami 68000 e 053248 | [cheviman/arcade-decomp](https://github.com/cheviman/arcade-decomp) | — | ★36, ativo | ferramentas para decompilar em C conferido contra o MAME (`compare_m68k_with_mame.py`); cada jogo inclui o núcleo como submódulo |
| Model 2/3, Naomi (genérico) | [Vorlain/Arcade-LegacyPC-AutoToolkits](https://github.com/Vorlain/Arcade-LegacyPC-AutoToolkits) | — | ★0 | só alegação |

## Requisitos de build
| Projeto | Requisitos |
|---|---|
| cps2recomp / sf3comp | CMake, Ninja, C++20, Python 3, SDL 3, zlib. sf3comp: `cps3recomp/tools/translate.sh <set.zip> 0` e `collection.sh` |
| neogeorecomp | CMake 3.20+, C/C++ (MSVC 2022, gcc ou clang); SDL2 opcional (sem ele, só headless) |
| sunkpoet neogeo-recomp | CMake, Ninja, C++20, Python 3; no Windows, MSYS2 UCRT64 (`gcc cmake ninja python SDL3 zlib`) |
| vf4-recomp | `make`; pacotes por `tools/{mac,win,linux}/...` (Windows por cross-compile MinGW-w64) |

## Fontes (22/12/2026)
- READMEs dos repositórios acima e as páginas de releases.
- [heldgames: recompilados no Android](https://heldgames.com/guides/recompiled-games-android), [Gen1Recomp em portáteis](https://heldgames.com/guides/gen1recomp-handheld-setup), [ports nativos de arcade](https://heldgames.com/guides/arcade-native-ports-list).
- [MAME: sobre ROM sets](https://docs.mamedev.org/usingmame/aboutromsets.html).
- Pesquisa anterior: `../../arcade-recomp-pesquisa-bruta.md` (17/12).
