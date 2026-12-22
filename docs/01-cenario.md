# 01. Cenário do recomp de arcade (22/12/2026)

> Registro na íntegra da resposta à pergunta "como está o cenário de recomp arcade/MAME?" (22/12/2026). Nenhum projeto foi testado; os dados vêm dos READMEs e da API do GitHub.

---

O recomp de arcade está bem mais adiantado que o de Xbox 360. Desde a sua pesquisa de 17/12, a lacuna nº 1 da sua lista foi preenchida.

**Não existe "recomp do MAME".** O MAME é um emulador de centenas de placas diferentes. O recomp é feito por placa, porque cada uma tem sua CPU e seu chip de vídeo. A situação de cada uma hoje:

| Placa (CPU) | Situação | Principal projeto |
|---|---|---|
| **CPS-1/CPS-2** (68000) | **madura** | [CPS-2 Recomp](https://github.com/tmcleroy/cps2recomp): 380 estrelas, v2.7.0 de 18/12, 54 jogos (SF II, Alpha, MvC1, Darkstalkers...) |
| **CPS-3** (SH-2) | **novidade, beta** | [sf3comp](https://github.com/tmcleroy/sf3comp), do mesmo autor: os três SF III, os dois JoJo e o Red Earth. v0.5.0-beta.1 de 17/12, 120 estrelas |
| **Neo Geo** (68000) | alfa, parado desde 28/11 | [neogeorecomp](https://github.com/sp00nznet/neogeorecomp) e dezenas de ports de um mesmo autor (omegakatana92), quase sem estrelas e não verificados |
| **Naomi / Naomi 2** (SH-4) | alguns jogos | [VF4](https://github.com/mr-finster/vf4-recomp) (atualizado ontem); [Initial D 3](https://github.com/distilledorion-sketch/initial-d-arcade-stage-3-native-sh-4-recompilation-wip-) com o README marcado como obsoleto. **MvC2 e CvS2 continuam sem nada** |
| **Hyper Neo Geo 64** | um jogo | Samurai Shodown 64 (atualizado em 20/12) |
| **Model 2/3, Midway, Namco** | quase nada | só o [kit genérico do Vorlain](https://github.com/Vorlain/Arcade-LegacyPC-AutoToolkits), com 0 estrelas e sem validação |

**O sf3comp, pelo que diz o README** (não testei):
- Não emula nada: o código SH-2 vira C++ e o jogo entrega vídeo e som direto ao renderizador do port.
- O tempo de trabalho por quadro fica a menos de 2% de uma placa CPS-3 real, medido em 19 fases.
- Cada trecho traduzido é comparado com um interpretador, bloco a bloco.
- Traz modo treino completo, rollback online, widescreen e replays.
- Roda em Linux e Windows. Precisa dos ROM sets do próprio usuário (`sfiii3nr1`, `jojon` e outros).

**Comparando com os outros consoles:**
- Arcade é o caso mais leve. A CPU é simples (68000, SH-2), e a placa de vídeo costuma ser reimplementada inteira em vez de emulada. Por isso a sua 4700S roda qualquer um desses com folga, sem o problema de GPU e PCIe do Xbox 360.
- A dificuldade está no timing exato, que importa muito em jogo de luta competitivo, e no netcode.
- As lacunas continuam onde a CPU é mais complexa, como o SH-4 da Naomi (MvC2, CvS2, Guilty Gear) e as placas 3D da Sega e da Namco.

Atualizei o `arcade-recomp-lacunas.md` com uma seção "Atualização de 22/12/2026": o SF III e o JoJo saem da prioridade alta, e as ferramentas estão com os números de hoje. O resto do arquivo ficou como estava.

Se quiser, posso montar um `arcade-boilerplate/` como os outros. Também posso avaliar o **MvC2** (arcade Naomi ou a sua versão de PS2), que é a maior lacuna que você jogou.

---

> **Correção posterior (mesmo dia):** a linha da Naomi diz "MvC2 e CvS2 continuam sem nada". Na busca seguinte apareceu um recomp do MvC2 feito a partir da versão de **Xbox original** ([dalves408/mvsc2-recomp](https://github.com/dalves408/mvsc2-recomp)). A versão de arcade (Naomi) continua sem recomp. Ver `02-candidatos-por-interesse.md`.

> **Correção posterior 2 (mesmo dia):** o `sunkpoet-lang/neogeo-recomp` ainda **interpreta** o 68000 (a tradução para C++ é o próximo passo, pelo README). O único runtime de Neo Geo que já roda código traduzido é o `sp00nznet/neogeorecomp`. E há um caminho que esta resposta não cobriu: a **decompilação verificada contra o MAME** (cheviman: TMNT, Simpsons, Sunset Riders, OutRunners, SegaSonic). Ver `03-ferramentas-e-fontes.md`.
