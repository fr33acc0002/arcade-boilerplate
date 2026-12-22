# 06. Perfis relevantes no recomp de arcade

Levantamento de 22/12/2026 pela API do GitHub (repositórios públicos, seguidores, os 3 repositórios com mais estrelas). Ordem: dos mais sólidos tecnicamente para os menos verificados. "Técnica" resume o que o README de cada um afirma.

| Perfil | Desde | Foco | Principais projetos | Técnica que vale copiar |
|---|---|---|---|---|
| [tmcleroy](https://github.com/tmcleroy) | 2012 | Capcom CPS-1/2/3 (e outros) | cps2recomp ★380, soulcalibur2-recomp ★209, spelunkomp ★143, sf3comp ★120 | timing medido em placas reais e conferido contra FPGA; rotinas reescritas à mão conferidas chamada a chamada; frontend único (treino, rollback, CRT) reaproveitado entre placas |
| [cheviman](https://github.com/cheviman) | 2011 | Konami e Sega System 32 por **decompilação** | simpsons-port ★183, outrunners-port ★182, tmnt-port ★161, arcade-decomp ★36 | C legível conferido quadro a quadro contra o MAME (estado, imagem, som); núcleo compartilhado como submódulo; builds para Anbernic H700, R36S, Raspberry Pi, Switch, iOS |
| [mr-finster](https://github.com/mr-finster) | out/2026 | Sega (Model 1/2, Naomi 2) | vf3-recomp ★145, vf2-recomp ★129, vf1-recomp ★111, vf4-recomp ★34 | recompilação na partida a partir do ROM; interpretador mantido para conferir campo a campo e cobrir o que o mapa não achou; Linux ARM64 |
| [sp00nznet](https://github.com/sp00nznet) (Ned Heller) | 2013 | muitas plataformas (Neo Geo, XBLA, PC) | recomp-launcher ★220, neogeorecomp ★31; 386 repositórios | `--verify` contra Musashi; harness de conformidade; também o kit 360tools (ver `../../x360-boilerplate/`) |
| [QuietClubGames](https://github.com/QuietClubGames) (QuietDev) | 2018 | Hyper Neo Geo 64 | ReBusters2nd ★52, ReBuriki ★35, ReSho64 ★26 | runtime + front end para MIPS da HNG64, hardware portado do MAME |
| [distilledorion-sketch](https://github.com/distilledorion-sketch) | jul/2026 | Naomi 2 (Initial D 3) | ★182 e ★174 | AOT sem interpretador de reserva; testes de rota com fps mínimo registrado (59,8 em 60 Hz; 119,8-120,0 em 120 Hz) |
| [PocketLucho](https://github.com/PocketLucho) | nov/2026 | Sega e Midway | Planet-Harriers ★52, Virtua-Tennis ★34, MORTALKOMBAT-RECOMP ★31, NBA-JAM ★18 | NBA Jam refeito a partir do código-fonte original |
| [davidptrssvea](https://github.com/davidptrssvea) | fev/2026 | Namco (armas de luz) | Table-Tennis ★95, HOTD4-recomp ★88, Time-Crisis-4 ★68 | — |
| [nnnns75](https://github.com/nnnns75) | 2023 | Hyper Neo Geo 64 | Samurai Shodown 64 (I e II), Fatal Fury Wild Ambition | sobre o ReBuriki |
| [sunkpoet-lang](https://github.com/sunkpoet-lang) | ago/2026 | Neo Geo, Konami | neogeo-recomp ★20, SUNSET-RIDERS ★19 | estado determinístico por hash; proposta por OpenSpec antes de cada mudança |
| [dalves408](https://github.com/dalves408) | out/2026 | Xbox original | automodellista ★56, halo2 ★27, mvsc2-recomp ★14 | MvC2 pela versão de Xbox |
| [omegakatana92](https://github.com/omegakatana92) | 2021 | Neo Geo em massa | 190 repositórios, máx. ★11 | **não verificado**: volume alto, pouca evidência de teste |
| [alexbeavs-ps1-ports](https://github.com/alexbeavs-ps1-ports) (org) | set/2026 | PS1 (inclui versões de jogos de arcade) | 336 repositórios, máx. ★4 | **não verificado** |
| [Vorlain](https://github.com/Vorlain) | dez/2026 | "auto-toolkits" multiplataforma | máx. ★5 | **só alegação** |

## Padrões em comum dos projetos sólidos
1. **Oráculo sempre ligado:** interpretador, MAME, Flycast ou FPGA como referência, comparado bloco a bloco ou quadro a quadro.
2. **Determinismo:** hash do estado por quadro; é o que viabiliza testes automáticos, replays e rollback.
3. **Headless + roteiros de entrada:** rodar sem janela, com entradas gravadas, e comparar capturas.
4. **Nada do jogo no repositório:** o usuário traz o ROM set; tradução e extração na máquina dele.
5. **Frontend compartilhado** entre jogos da mesma família (menu, treino, online, CRT).

Mesmo método que valeu no PS1 (`../../ps1-boilerplate/docs/referencia/ps1-licoes-recompilacao-estatica.md`).
