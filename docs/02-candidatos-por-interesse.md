# 02. Candidatos por interesse: jogos de arcade sem recomp (22/12/2026)

> Registro na íntegra da resposta a "liste 10 jogos MAME que a comunidade tem interesse mas ninguém fez ainda" (22/12/2026). Buscas feitas na API do GitHub (nome do jogo + "recomp" e variações) e na lista de repositórios do omegakatana92.

---

Aqui vão 10 jogos de arcade muito jogados (no Fightcade, em torneios e em fliperama) que, numa busca de hoje (22/12), não têm nenhum recomp no GitHub. Busquei pelo nome do jogo + "recomp" e por variações (siglas, "native port") e conferi os repositórios do omegakatana92, que publica muitos ports de Neo Geo.

| # | Jogo | Placa (CPU) | Por que há interesse | Dificuldade provável |
|---|---|---|---|---|
| 1 | **Mortal Kombat II / Ultimate MK3** | Midway T/Wolf (TMS34010) | marcos da série, ainda jogados online | **alta**: a CPU é rara e nenhuma ferramenta de recomp trata dela |
| 2 | **Teenage Mutant Ninja Turtles** (1989) | Konami (68000) | clássico de co-op para 4 jogadores no Fightcade | média; existem recomps do Turtles in Time, mas não deste |
| 3 | **X-Men** (Konami, 1992) | Konami (68000) | co-op para 6 jogadores, muito pedido | média |
| 4 | **The King of Fighters 2001** | Neo Geo (68000) | a lacuna que sobrou na série: de '96 a 2003 só falta ele | **baixa**: o mesmo caminho dos outros KOF de Neo Geo |
| 5 | **The King of Fighters '94** (e o '95 de arcade) | Neo Geo | origem da série; o '95 só tem recomp da versão de PS1 | baixa |
| 6 | **Samurai Shodown III** | Neo Geo | o único da série principal sem recomp (I, II, IV e V têm) | baixa |
| 7 | **Windjammers** | Neo Geo | um dos favoritos do Fightcade | baixa |
| 8 | **Metal Slug 2** | Neo Geo | buraco na série: 1, 3, 4, 5 e X têm | baixa |
| 9 | **Fatal Fury Special / Art of Fighting** | Neo Geo | clássicos da SNK; existem FF3 e Real Bout, mas não estes | baixa |
| 10 | **Power Stone 1 e 2** | Naomi (SH-4) | muito lembrados, sem relançamento moderno | alta: SH-4 com gráficos 3D, e só existem 2 ou 3 recomps de Naomi |

**Para ler a tabela:**
- **"Interesse" é minha avaliação**, com base no que é muito jogado no Fightcade e em torneios. O Fightcade não publica ranking, então não é estatística verificada.
- **"Ninguém fez" quer dizer que não achei repositório público.** Pode existir com outro nome ou em privado.
- Os jogos de Neo Geo (de 4 a 9) são os mais fáceis. Existe um runtime de Neo Geo pronto (neogeorecomp) e dezenas de ports de outros jogos da mesma placa para servir de modelo. O KOF 2001 e o Metal Slug 2 seriam um bom primeiro projeto.

**Saíram da lista desde a sua pesquisa de 17/12:**
- **Street Fighter III, JoJo e Red Earth:** agora têm o sf3comp (CPS-3).
- **Marvel vs. Capcom 2:** tem um [recomp da versão de Xbox original](https://github.com/dalves408/mvsc2-recomp), com 14 estrelas e ativo. A de arcade continua sem.
- **Capcom vs. SNK 2:** tem um port de Dreamcast (para macOS, com 1 estrela).
- **NBA Jam:** já tem [port de arcade](https://github.com/PocketLucho/NBA-JAM---Recompiled), refeito a partir do código-fonte original.
- **Sunset Riders:** tem dois ports, um da versão de arcade e um da de SNES.

**Sem nenhum resultado também** (de reserva): Puzzle Bobble, Daraku Tenshi, Tekken 3 de arcade e Guilty Gear XX. O Guilty Gear XX Accent Core +R tem versão oficial no Steam, então há pouco motivo para um recomp.

Registrei a novidade do MvC2 e a lista do que a busca não encontrou no `arcade-recomp-lacunas.md`, na seção de atualização de hoje.

---

> **Correção posterior (mesmo dia, 22/12/2026).** A busca acima usou "recomp" e variações; repetida com "decomp" e "port", ela achou ports de dois jogos da lista:
> - **#1 Mortal Kombat II / UMK3:** tem [PocketLucho/MORTALKOMBAT-RECOMP](https://github.com/PocketLucho/MORTALKOMBAT-RECOMP) (★31): MK, MK II, MK3 e UMK3 numa aplicação, na mesma base do NBA Jam (placas T-Unit e Wolf Unit). Há também uma decompilação inicial do UMK3 de arcade ([DabDavis](https://github.com/DabDavis/UMK3-Arcade-Decomp), ★1).
> - **#2 TMNT (1989):** tem [cheviman/tmnt-port](https://github.com/cheviman/tmnt-port) (★161), feito da decompilação verificada contra o MAME, com builds para PC, Raspberry Pi, Switch, Android, iOS e Anbernic.
> - **#10 Power Stone:** continua sem port de arcade, mas há uma decompilação **da versão de Dreamcast** em andamento ([Subarasheese](https://github.com/Subarasheese/powerstone-decomp), ★12; o 2 também, ★6).
>
> **Substitutos** (zero resultado com "recomp", "decomp" e "port"): **Puzzle Bobble / Bust-a-Move** (Neo Geo/Taito), **Daraku Tenshi** (Psikyo), além de Magical Drop, Neo Turf Masters, Twinkle Star Sprites, Aero Fighters e Last Resort (Neo Geo). Os itens 3 a 9 continuam sem resultado com as três palavras.
