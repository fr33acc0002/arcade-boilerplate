# 04. Desempenho: máquina modesta e portáteis chineses

Pesquisa de 22/12/2026. **Nada medido aqui**: números das fontes, com a origem ao lado.

## 0. Arcade é o caso leve, mas "velocidade certa" não é "máxima"
- As CPUs (68000 a 8-16 MHz, SH-2 a 25 MHz, SH-4 a 200 MHz) traduzidas para código nativo custam pouco. O custo real está no vídeo e no som e em **recursos extras** (run-ahead, rollback, shaders).
- Os bons ports **reproduzem a lentidão da placa original** (slowdown). Jogo "lento" num port fiel pode ser fidelidade, não falta de máquina: o CPS-2 Recomp tem **Slowdown → None** para dar todos os ciclos.
- Medir sempre o tempo de quadro, não só o fps (60 fps com picos ainda trava).

## 1. Na máquina modesta (AMD 4700S, 16 GB, RX 6600)
| Situação | O que fazer |
|---|---|
| Jogar os ports prontos (CPS-1/2/3, Neo Geo, Naomi 2) | sobra máquina: as releases rodam no Steam Deck, mais fraco que ela |
| Compilar | ports de arcade geram pouco código (comparado ao Xbox 360); `-j 4` a `-j 8` sem risco de RAM. O VF4 recompila o SH-4 **a cada partida** na máquina do usuário |
| PCIe 2.0 x4 da 4700S | irrelevante aqui: arcade 2D manda pouco dado à GPU por quadro |
| Latência | ligar o run-ahead em **Auto** (CPS-2 Recomp escolhe quantos quadros a máquina aguenta, nunca além do atraso do próprio jogo); testar **Early frame** (~6 ms a menos, experimental) |
| Vsync e ritmo | com monitor de 60 Hz, deixar o port sincronizar; para CRT, o modo exato da placa (59,637 Hz no CPS-2, 59,60 Hz no CPS-3) |

## 2. Portáteis chineses (para o futuro)
### Quem roda onde (22/12/2026)
| Port | Android | Linux ARM64 | Observação |
|---|---|---|---|
| CPS-2 Recomp | **sim**: Android 9+, ARM 64 bits, **Vulkan** | sim (ARM64, SteamOS incluído) | tela de toque ou controle Bluetooth/USB |
| sf3comp | **sim**: Android 9+, ARM 64 bits | só x86_64 por enquanto | Android testado **só no emulador do Android**, ainda não num aparelho |
| VF4 Recomp (Naomi 2) | não | **sim** (Raspberry Pi 5; Ubuntu 22.04, Debian 12) | 3D; renderizador na CPU ou na GPU |
| cheviman (TMNT, Simpsons, OutRunners, SegaSonic) | APK feito no PC | **Anbernic H700** (pasta PORTS do firmware de fábrica); Raspberry Pi 3+ | OutRunners: 60 fps num R36S **pulando ~1/4 dos quadros nas corridas** (alegação do projeto); SegaSonic jogado num RG40XX H |
| neogeorecomp | não (README descarta Android) | não declarado | — |

### Faixas de aparelho (o que esperar; inferência a partir dos requisitos)
| Faixa | Exemplos | SoC / GPU | Arcade 2D | Arcade 3D (Naomi 2) |
|---|---|---|---|---|
| Entrada Linux | R36S, Anbernic RG35XX/RG40XX (H700), Miyoo | RK3326 / H700 (Cortex-A53, Mali-G31/G32), GLES; Vulkan incerto | só ports com build ARM Linux e leves (cheviman). Os que exigem **Vulkan** (CPS-2 Recomp) dependem do driver | não |
| Entrada Android | Retroid Pocket 4/5 básicos, Anbernic RG Android | Unisoc T618/T820, Dimensity 900/1100 | CPS-2 Recomp provável; sf3comp a testar | incerto |
| Média/alta Android | Retroid Pocket 5/6, AYN Odin 2/3, Thor | Snapdragon 865 / 8 Gen 2+ (Adreno) | sobra | provável (falta build Android) |
| x86 | Steam Deck, Legion Go, ROG Ally | AMD | sobra (testado pelos autores) | sim |

### Contornos para aparelho fraco
- **Desligar primeiro o que custa CPU extra:** run-ahead (re-executa quadros), rewind, shaders RetroArch (CRT/xBRZ), escala suave.
- **Escala inteira** e resolução nativa da placa (sem upscale).
- **Pular quadros só na apresentação**, nunca na lógica (técnica do OutRunners no R36S).
- Preferir **GLES ou o renderizador na CPU** onde o Vulkan do aparelho é ruim (Mali antigo); o VF4 permite escolher CPU, GPU ou Auto.
- **Calor:** portáteis caem de 60 para 30 fps quando esquentam (relatos no heldgames); limitar a 60 Hz e evitar modos de 90/120 Hz.
- Online com rollback custa CPU (re-simulação); num aparelho fraco, preferir delay fixo.
- Build próprio: `-O2 -mcpu=<núcleo do aparelho>` (ex.: `cortex-a53`, `cortex-a55`) e LTO; a 4700S pode fazer o cross-compile.

## 3. O que ainda falta medir (ver `08-lacunas.md`)
Nenhuma fonte publica fps de CPS-2 Recomp, sf3comp ou VF4 em portátil Android ou Linux.
