# droid-tycoon-calculator

## Como testar (convenção da Story Games)

Toda história do `backlog/` que vai para `qa/` traz no `item.md` uma seção **`## Como testar`**
(pode ter complemento: `## Como testar no jogo`, `## Como testar no Play Mode`) com o passo a
passo para validar **dentro do jogo/app**: onde ir, o que fazer e o que deve acontecer.

- Se não dá para escrever esse passo a passo, a fatia está errada: falta um caminho jogável até a
  história. Reduza a fatia ou inclua o caminho, antes de mandar para `qa/`.
- O [Story Games Tracker](https://github.com/story-games/story-games-tracker) lê essa seção para
  montar a fila de QA e sinaliza os itens em `qa/` que não a têm.

## Versões (convenção da Story Games)

Todo trabalho do `backlog/` diz **em que versão sai**, e o projeto declara seus **marcos**.

- **`version:` na épica** (`backlog/_epicas/<id>.md`, frontmatter), em semver sem "v"
  (`version: 0.5.0`): a versão em que a épica sai. Os itens **herdam** da épica; um item só leva
  `version:` própria quando foge da épica (ex.: uma história de combate que fica para depois).
- **`backlog/VERSOES.md`** lista os marcos com nome do projeto, numa tabela:

  | Marco | Versão | Alvo |
  |---|---|---|
  | mvp | 0.1.0 | |
  | steam | 0.5.0 | 2027-03-01 |

  O **Alvo** (data `AAAA-MM-DD`) é opcional.
- Ao refinar uma épica ou um item novo, decidir a versão junto com o escopo. Escopo novo que surge
  no meio vai para uma versão posterior, a não ser que seja essencial para o marco atual.
- Item em `done/` não precisa de versão. O que não está feito e não tem versão (nem pela épica)
  aparece como **"sem versão"** no tracker.
- O [Story Games Tracker](https://github.com/story-games/story-games-tracker) usa a versão e os
  marcos para mostrar quanto falta para cada marco e prever quando ele chega, pelo ritmo real
  das últimas 8 semanas (itens entrando em `done/`), comparando com o alvo quando houver.
