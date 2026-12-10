# NagaiLab BINGO

A big-screen BINGO caller to use with paper cards. It is a static site with no build step, so this repository can be deployed to Vercel (or any static host) as is.

## How it runs

- **Auto mode (on by default):** a new spin starts every 10 seconds. Between spins, Chip (the casino-chip mascot) shares a piece of BINGO trivia with a countdown.
- Press **SPIN** or Space to spin right away. **Auto: ON / OFF** pauses or resumes the countdown.
- Browsers only allow sound after the first click or key press, so click anywhere once to turn the sound on.

| Action | Key |
| --- | --- |
| Spin now / close the chance screen | Space / Enter |
| Auto on / off | A |
| Fullscreen | F |
| Sound and BGM on / off | M |
| Undo last call | Z |
| Force a Nagai Chance next (rehearsal) | Shift + C |
| Force a nudge gag next (rehearsal) | Shift + N |

⚙ Settings: number range (75 / 90 / 99), Nagai Chance rate, nudge gag rate, BGM volume and song. Called numbers and settings are saved in the browser.

## Effects

- Two-digit slot reels (a tens digit of 0 shows as blank). Spin length is random; the ones reel crawls slowly before it stops.
- The confirmed digits glow, the full number appears huge, then flies into the board on the right.
- Nudge gag: after a cut-in, Chip pushes one reel by one step.
- Nagai Chance: a cut-in interrupts the spin and a roulette picks one square on the card that players may open. Chosen squares are recorded on the mini card on the right. In auto mode the chance screen closes by itself after 12 seconds.

## BGM

`bgm/intro.*` plays once, then `bgm/loop.*` loops seamlessly (ogg first, mp3 as a fallback). Opening `index.html` straight from disk blocks the BGM files, so serve it from a web server.
