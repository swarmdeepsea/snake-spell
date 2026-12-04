# Snake Spell: a typing game for kids

**Play:** https://swarmdeepsea.github.io/snake-spell/

A rail shooter for kids who are just learning the keyboard. You ride down a path that runs into the distance, and silly snakes slither toward you carrying letters or words. Type what's on a snake's bubble to zap it into stars.

## How it teaches
- **Six worlds, each a level**: Meadow (home keys a s d f j k l), Jungle (more letters), Desert (all letters), Snowy Pass (tiny words: cat, sun), Candy Canyon (4-letter words: frog, jump), Starry Night (5 to 6-letter words: tiger, banana). Each world has its own sky, path and roadside scenery.
- **Gentle mode** (tick it on the start screen): no hearts, and snakes stop and wait for the child. Press 🏁 to finish and see the results.
- **Adapts to the child**: 12 clean zaps moves up a level; a run of misses slows the snakes down and can step back a level.
- **Voice coach** (browser speech, no account or download): says each new word, and for letters or after a wrong key says the key and which finger to use ("F. Left pointer finger."), so pre-readers can play. Toggle with the 🗣️ button.
- **Boss Snake** every 15 snakes: a big crowned snake carrying three words. Beat it for 150 stars and a heart back.
- **Golden snakes** sometimes appear: zap one to freeze every snake for 4 seconds.
- **Finger hint** above the keyboard: "Next: J · right pointer finger".
- **On-screen keyboard** lights up the next key in its finger colour, so beginners find keys without hunting. Tap it on a tablet.
- **Gentle by design**: no blood or scary stuff. Snakes puff into stars, and a snake that reaches the ranger just "boops" a heart away.
- Progress (last level reached) is saved in the browser. Pauses when the window loses focus or on Esc.

## Tech
One self-contained `index.html` (Canvas 2D + Web Audio, no libraries, no build step). Open it locally or host it anywhere static. `og.jpg` is the Open Graph image.

Built for [poidh bounty #1573](https://poidh.xyz/base/bounty/1573). MIT licensed.
