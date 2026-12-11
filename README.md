# NagaiLab BINGO

A big-screen BINGO caller to use with paper cards. It is a static site with no build step, so this repository can be deployed to Vercel (or any static host) as is.

## How it runs

- **Title → tutorial → game:** the page opens on a title screen. START (or Space) shows a 5-step tutorial in English and Japanese (→ / ← to page, Esc to skip), then the game begins. If a game is in progress, the title offers Continue or New game.

- **Auto mode (on by default):** a new spin starts every 20 seconds (10 seconds right after a Nagai Chance or the reach check). Between spins, either Chip shares “Chip's Tips” (BINGO trivia) or Mr. Date shares “Mr. Date's Words” (a little spicy), in English and Japanese, with a countdown.
- Press **SPIN** or Space to spin right away. **Auto: ON / OFF** pauses or resumes the countdown.
- Sound starts when START is pressed on the title screen (browsers block sound until the first click).

| Action | Key |
| --- | --- |
| Spin now / close the chance screen | Space / Enter |
| Auto on / off | A |
| Fullscreen | F |
| Sound and BGM on / off | M |
| Undo last call | Z |
| Force a Nagai Chance next (rehearsal) | Shift + C |
| Force a nudge gag next (rehearsal) | Shift + N |
| Force the reach check after the next call (rehearsal) | Shift + R |

⚙ Settings: number range (75 / 90 / 99), Nagai Chance rate, nudge gag rate, BGM volume and song. Called numbers and settings are saved in the browser.

## Effects

- Two-digit slot reels (a tens digit of 0 shows as blank). Spin length is random; the ones reel crawls slowly before it stops.
- The confirmed digits glow, the full number appears huge, then flies into the board on the right.
- Nudge gag: after a cut-in, Chip pushes one reel by one step.
- Nagai Chance: Mr. Date (a tall young dealer) interrupts the spin with a cut-in, and his roulette picks one square on the card that players may open. The chance screen is shown in English and Japanese, and Mr. Date demonstrates opening the square on a paper card. Chosen squares are recorded on the mini card on the right. In auto mode the chance screen closes by itself after 12 seconds.

- Reach check: once per game, somewhere between the 15th and 18th call (random), a 30-second break. Chip appears on the left and asks who is one away from BINGO, then says something kind; at that moment Mr. Date slides in on the right with “From here you'll get four reaches… and still no BINGO ♩”. Space or Skip ends it early.

## BGM

`bgm/intro.*` plays once, then `bgm/loop.*` loops seamlessly (ogg first, mp3 as a fallback). Opening `index.html` straight from disk blocks the BGM files, so serve it from a web server.

Sound effects in `sfx/`: `cheer.mp3` (stadium cheer) plays on the Nagai Chance cut-in and the reach-check punchline; `applause.mp3` (cheers and applause) plays when a number is shown big, when a chance square is decided and at the end of the tutorial.
