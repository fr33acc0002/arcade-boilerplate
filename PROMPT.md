# Prompt: etapa 1 de um jogo de arcade (rascunho)

Rascunho de 22/12/2026, ainda **não usado**. Trocar `<JOGO>`, `<PLACA>`, `<ROM SET>` e `<CAMINHO>` antes de colar. Abrir o Claude Code numa pasta nova com nome genérico (`recomp/arcade-title-a/`).

```
Quero avaliar um port nativo para PC do "<JOGO>" (<PLACA>) por recompilação estática, só para uso pessoal e não comercial.
Tenho o ROM set <ROM SET> do meu próprio dump em: <CAMINHO>
Nada de ROM vai para repositório, docs ou serviço externo. Não baixe ROMs nem BIOS.

Leia antes de qualquer coisa:
- recomp/CLAUDE.md (regras do usuário) e recomp/arcade-boilerplate/CLAUDE.md
- recomp/arcade-boilerplate/docs/01-cenario.md a 06-perfis.md e 08-lacunas.md
- O método que já funcionou no PS1: recomp/ps1-boilerplate/docs/referencia/ps1-licoes-recompilacao-estatica.md

Regras fixas:
- Responder em português. Nomes de arquivos e pastas sem marca registrada.
- Não commitar nem dar push sem eu pedir. Status a cada 3 minutos em processos longos.
- Toda afirmação de desempenho ou timing com número medido; o resto marcado "não testado".

ETAPA 1: só leitura e planejamento. Não instale, não compile:
1. Rebusque o jogo no GitHub (nome em inglês, japonês, sigla) e diga se alguém já fez.
2. Escolha o framework da mesma placa (CPS-2 Recomp, neogeorecomp, sf3comp ou outro) e leia o README, a licença e um port já feito com ele.
3. Compare o jogo com esse port: CPU, chips de vídeo e som, proteção ou criptografia do ROM set.
4. Liste os riscos (timing, áudio, proteção, netcode) e o que falta no framework.
5. Salve em docs/PLANO.md, crie docs/FEASIBILITY.md, docs/DEVLOG.md e docs/ISSUES.md, e ESPERE minha aprovação.
```
