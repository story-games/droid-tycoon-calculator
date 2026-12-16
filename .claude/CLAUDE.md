# droid-tycoon-calculator

## Como testar (convenção da Story Games)

Toda história do `backlog/` que vai para `qa/` traz no `item.md` uma seção **`## Como testar`**
(pode ter complemento: `## Como testar no jogo`, `## Como testar no Play Mode`) com o passo a
passo para validar **dentro do jogo/app**: onde ir, o que fazer e o que deve acontecer.

- Se não dá para escrever esse passo a passo, a fatia está errada: falta um caminho jogável até a
  história. Reduza a fatia ou inclua o caminho, antes de mandar para `qa/`.
- O [Story Games Tracker](https://github.com/story-games/story-games-tracker) lê essa seção para
  montar a fila de QA e sinaliza os itens em `qa/` que não a têm.
