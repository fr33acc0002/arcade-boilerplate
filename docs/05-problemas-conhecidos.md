# 05. Problemas conhecidos e soluções

Coletado em 22/12/2026 dos READMEs (CPS-2 Recomp, sf3comp, neogeorecomp, sunkpoet neogeo-recomp, VF4, cheviman). **Nada reproduzido aqui ainda.**

## ROM sets (o problema mais comum)
| Problema | Solução | Fonte |
|---|---|---|
| Set "split" sem o set pai | pôr o zip do set pai ao lado, ou usar um set **non-merged** do MAME atual (o mais seguro) | CPS-2 Recomp |
| Set antigo sem o arquivo `.key` (CPS-2 cifrado) | atualizar o set para o do MAME atual | CPS-2 Recomp |
| Outra **revisão** do programa | não funciona: cada port é feito do programa de uma versão; outras **regiões** da mesma versão funcionam em muitos jogos | CPS-2 Recomp (`docs/VERSIONS.md`) |
| Gráficos ou samples de outro dump | joga, com aviso | CPS-2 Recomp |
| Programa cifrado do CPS-3 | o port calcula a chave do próprio set ao iniciar; nenhuma chave é distribuída | sf3comp |
| Neo Geo cifrado (KOF '98, 2002) e bootlegs | decriptação em tempo de execução; bootlegs com pipeline separado | sunkpoet neogeo-recomp |

## Build
| Problema | Solução | Fonte |
|---|---|---|
| "SDL2 not found" | só aviso: o build fica sem janela (headless). No Windows, `-DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake` com `sdl2` | neogeorecomp |
| Código não alcançado pela tradução | cai no interpretador; `--dump-misses` lista os pontos de entrada para retraduzir | neogeorecomp; sf3comp |
| Divergência entre nativo e original | `--verify` reexecuta cada bloco no interpretador e compara registradores, flags e escritas | neogeorecomp; sf3comp; VF4 |
| Código gerado ou ROM publicados por engano | nunca commitar `generated/`, `work/` nem ROMs | todos |

## Execução
| Problema | Solução | Fonte |
|---|---|---|
| Windows: "protegeu o seu PC" | programa não assinado: Mais informações → Executar assim mesmo | sf3comp; CPS-2 Recomp |
| macOS: app não notarizado | clique direito → Abrir na primeira vez; mover para Aplicativos antes, para poder se atualizar | CPS-2 Recomp; VF4 |
| Pasta sem permissão de escrita (Program Files, /Applications) | o port usa a pasta de dados do usuário; ou mover para uma pasta própria (modo portátil) | VF4; CPS-2 Recomp |
| Jogo "lento" em certos trechos | é o slowdown da placa original, reproduzido de propósito; **Slowdown → None** para tirar | CPS-2 Recomp |
| Trilhas customizadas no online | desligadas no online (os dois lados precisam do mesmo estado) | CPS-2 Recomp |
| Android sem testes em aparelho real | sf3comp: testado só no emulador do Android até a v0.5 | sf3comp |
| OutRunners no R36S | build de R36S ainda fora da release 1.3.2 | heldgames |
| Defeito gráfico ou de som | relatar com o `log.txt` da pasta de dados (VF4); F9 mostra fps e tempos | VF4 |

## Mapa de recursos de depuração (para o nosso projeto)
- `--headless --frames N --screenshot N:arquivo --record arquivo.mp4 --input roteiro.txt` (neogeorecomp): execução repetível sem janela.
- Hash do estado inteiro a cada quadro (`--hash-log`, sunkpoet): base para testes e netplay.
- Comparação quadro a quadro com o MAME (cheviman `arcade-decomp`) ou com núcleos FPGA (CPS-2 Recomp).
- Referência instrumentada do Flycast com logs, roteiros de entrada e dumps (VF4 `tools/ref`).
