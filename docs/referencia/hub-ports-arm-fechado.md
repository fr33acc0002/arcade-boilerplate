# OldBits Hub (oldbits.net): de onde vêm os ports

Investigação de 22/12/2026, só leitura (páginas do site, API do GitHub, wiki do PortalOS). Conclusões marcadas como **fato** (visto na fonte) ou **hipótese**.

## O que é (fato)
- "OldBits Hub": catálogo e lançador de ports nativos para **portáteis ARM Linux** (R36S como base de teste; ArkOS, dArkOS, ROCKNIX, muOS, Knulli, EmuELEC; Trimui pelo PortalOS).
- Cerca de 190 títulos, quase todos de **Xbox original, PS2 e GameCube** (Futurama, XIII, Ninja Gaiden Black, Guitar Hero, F-Zero GX, Resident Evil 4 em acesso antecipado...). **Não é foco arcade.**
- Equipe citada só por apelido: Zeppelin (desenvolvedor principal), Zorak, Nilo (site), Sudo (segurança). Sem GitHub, Discord nem Patreon.
- Diz "recompilamos cada jogo para rodar nativo" e "tudo é grátis". O único crédito em páginas de jogo: "pedido por um apoiador" (nome omitido aqui) (F-Zero GX).
- **Nenhuma página credita autor original, repositório de origem, versão ou licença.**
- O hub é **software proprietário** (wiki do PortalOS); o PortalOS só traz um instalador MIT que baixa o hub e confere o SHA-256.
- O hub **se recusa a rodar com o servidor SSH do firmware ligado** (wiki do PortalOS). A maioria dos jogos pede arquivos do jogo original do usuário.

## Coincidência com projetos públicos (fato: os repositórios existem)
| Título no OldBits | Projeto público | Licença | Ferramenta |
|---|---|---|---|
| Futurama (Xbox) | [hiburn8/Futurama-The-Game-The-Recomp](https://github.com/hiburn8/Futurama-The-Game-The-Recomp) ★76 (+ [port Android](https://github.com/GenissonEmilio/Futurama-Android)) | CC0 | — |
| F-Zero GX (GameCube) | [ethannicholas/fzerogx-recomp](https://github.com/ethannicholas/fzerogx-recomp) ★22 | MIT | [gcn-recomp](https://github.com/ethannicholas/gcn-recomp); já tem build ARM64 e Android |
| Guitar Hero (PS2) | [noahbaxter/GHClassic](https://github.com/noahbaxter/GHClassic) ★69 | **GPL-3.0** | fork do [PS2Recomp](https://github.com/ran-j/PS2Recomp) |
| Taz: Wanted | [antonio-padalino/taz-wanted-recomp](https://github.com/antonio-padalino/taz-wanted-recomp) | MIT | x86→C (a versão de PC) |
| Worms 3D | [dustin4d/worms3d-recomp](https://github.com/dustin4d/worms3d-recomp) ★0 | — | — |
| Resident Evil 4 (PS2) | [dj05-cmd/Re4-Android-Recomp](https://github.com/dj05-cmd/Re4-Android-Recomp) ★0 | — | — |
| Alien Hominid | [AlienHominid-Recompiled-ios](https://github.com/asad67671212-sudo/AlienHominid-Recompiled-ios) ★1 | — | — |
| Cel Damage, Ninja Gaiden Black, XIII, Micro Machines, Xiaolin Showdown | **nada público achado** | — | — |

## Leitura (hipótese)
- O catálogo coincide com recomps públicos de autores diferentes, feitos com ferramentas diferentes (PS2Recomp, gcn-recomp...). O mais provável é que o OldBits **adapte e compile para ARM Linux projetos de terceiros**, somando ports próprios onde não há nada público (Cel Damage, NG Black, XIII). Nada no site confirma nem desmente.
- Se algum build derivar de projeto **GPL-3.0** (ex.: GHClassic), a licença exige oferecer o código-fonte; o site não oferece. É um ponto a observar, **não uma acusação**: não há prova de que o build venha desse projeto.
- Para aprender técnica, **o OldBits não ajuda** (fechado, sem créditos). Os projetos de origem prováveis acima, sim: são abertos e documentados.

## Técnicas para portáteis que dá para tirar dos projetos de origem
- gcn-recomp (F-Zero GX): `build-android.ps1` faz cross-compile de `libfzerogx.so` para arm64; build Windows ARM64.
- PS2Recomp (GHClassic): recomp de PS2 com o código original "quase sem mudanças".
- Base comum para chegar ao ARM Linux: o código gerado é C/C++ portável, então basta trocar o alvo do compilador (aarch64) e a camada SDL/GLES. O toolchain Docker `ghcr.io/loveretro/tg5050-toolchain` (citado pelo PortalOS) serve para os Trimui.

## Fontes
- [oldbits.net](https://oldbits.net/) (páginas /about, /how-to-install, /catalog, /games e 8 páginas de jogo).
- [PortalOS: wiki do OldBits Hub](https://github.com/hagvalfar/PortalOS/wiki/OldBits-Hub), [PortalOS](https://github.com/hagvalfar/PortalOS).
- Não confundir com o **Museu OldBits** (oldbits.com.br), canal brasileiro de preservação sem relação aparente.
