# Markas's Arcade

A dependency-free browser game hub that runs entirely on GitHub Pages.

**Play it here:** https://markas74.github.io/A/

## Games

- **Flappy Bird** (`/games/flappy/`) - Tap/space to flap through pipes.
- **Snake** (`/games/snake/`) - Arrow keys/WASD/swipe to eat apples and grow.
- **2048** (`/games/2048/`) - Arrow keys/WASD/swipe to merge tiles.
- **Solitaire** (`/games/solitaire/`) - Classic Klondike solitaire.
- **Water Sort** (`/games/watersort/`) - Pour and sort colored water into tubes.
- **Block Puzzle** (`/games/blockpuzzle/`) - Place shapes and clear rows/columns on a 10x10 board.
- **Fruit Merge** (`/games/fruitmerge/`) - Drop fruit and merge matching pairs into bigger fruit (Suika-style).
- **Pong** (`/games/pong/`) - Mouse/touch/keyboard paddle vs CPU.
- **Breakout** (`/games/breakout/`) - Bounce the ball and clear the bricks.
- **Tetris** (`/games/tetris/`) - Stack blocks and clear lines.
- **Minesweeper** (`/games/minesweeper/`) - Clear the board without hitting mines.
- **Tic-Tac-Toe** (`/games/tictactoe/`) - Classic Xs and Os vs CPU or 2-player.
- **Memory Match** (`/games/memory/`) - Flip cards and find matching pairs.
- **Dino Run** (`/games/runner/`) - Endless runner, jump over obstacles.
- **Connect 4** (`/games/connect4/`) - Drop discs and connect four in a row.
- **Whack-a-Mole** (`/games/whackamole/`) - Bonk moles for a high score.
- **Night Shift** (`/games/nightshift/`) - Original FNAF-style camera/power survival horror.
- **Pixel Platformer** (`/games/platformer/`) - Side-scrolling jump-and-run levels.
- **Space Blaster** (`/games/spaceblaster/`) - Alien wave shooter.
- **Asteroids** (`/games/asteroids/`) - Thrust and blast asteroids.
- **Frog Hop** (`/games/froghop/`) - Frog-crossing road/river game.
- **Simon Says** (`/games/simon/`) - Memory pattern game.
- **Markrillion** (`/games/markrillion/`) - Seven prompts per game (from 160+ prompts), five rarity tiers, 30,000+ answers: the nichest answer scores the most, with a small typo autocorrector.
- **Tower Defense** (`/games/towerdefense/`) - Build/upgrade towers across 3 maps and defend against 25 waves.
- **Reaction Time** (`/games/reaction/`) - Click as fast as you can when the screen turns green.
- **Rock Paper Scissors** (`/games/rps/`) - Play the classic hand game vs the computer.
- **Guess the Number** (`/games/guess/`) - Find the secret number with higher/lower hints.
- **Hangman** (`/games/hangman/`) - Guess letters to reveal the hidden word.
- **Typing Speed Test** (`/games/typing/`) - Measure your WPM and accuracy on a short prompt.
- **Lights Out** (`/games/lightsout/`) - Toggle lights to turn them all off.
- **Sliding Puzzle** (`/games/sliding/`) - Slide tiles into numerical order.
- **Word Scramble** (`/games/wordscramble/`) - Unscramble letters to find the word.
- **Quick Math** (`/games/quickmath/`) - Solve as many math problems as possible in 60 seconds.
- **Aim Trainer** (`/games/aim/`) - Click targets quickly to test speed and accuracy.
- **Stack Tower** (`/games/stack/`) - Drop moving blocks precisely to build a tower.
- **Dodger** (`/games/dodger/`) - Dodge falling blocks and survive.
- **Color Match** (`/games/colormatch/`) - Pick the ink color, not the word.
- **Maze Runner** (`/games/maze/`) - Navigate a randomly generated maze.
- **Higher or Lower** (`/games/higherlower/`) - Guess if the next number is higher or lower.
- **Blackjack** (`/games/blackjack/`) - Classic blackjack vs the dealer.
- **Word Guess** (`/games/wordguess/`) - 5-letter word guessing with clues.
- **Sudoku** (`/games/sudoku/`) - Fill the 9x9 grid (easy/medium/hard).
- **Flag Guesser** (`/games/flags/`) - Multiple-choice flag quiz covering countries around the world, plus a historic flags section.
- **Test Your Football Knowledge** (`/games/football-quiz/`) - Multiple-choice soccer trivia with 1,000+ questions.

## Why this works well on restricted networks

- No external scripts, fonts, images, or CDNs (everything is inline in each HTML file).
- No trackers or third-party embeds.
- Static files served from your own GitHub Pages URL.

Blocking depends on the network/filter rules, so no site can be guaranteed "unblocked" everywhere. Hosting this on **your own** GitHub Pages repo/domain usually gives you the best chance.

## Run locally

No build step or dependencies. Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```text
.
├── index.html          # Arcade homepage
├── games/
│   ├── flappy/         # Flappy Bird
│   ├── snake/          # Snake
│   ├── 2048/           # 2048
│   ├── solitaire/      # Solitaire (Klondike)
│   ├── watersort/      # Water Sort
│   ├── blockpuzzle/    # Block Puzzle (10x10)
│   ├── fruitmerge/     # Fruit Merge (Suika-style)
│   ├── pong/           # Pong
│   ├── breakout/       # Breakout
│   ├── tetris/         # Tetris
│   ├── minesweeper/    # Minesweeper
│   ├── tictactoe/      # Tic-Tac-Toe
│   ├── memory/         # Memory Match
│   ├── runner/         # Dino Run
│   ├── connect4/       # Connect 4
│   ├── whackamole/     # Whack-a-Mole
│   ├── nightshift/     # Night Shift (horror survival)
│   ├── platformer/     # Pixel Platformer
│   ├── spaceblaster/   # Space Blaster
│   ├── asteroids/      # Asteroids
│   ├── froghop/        # Frog Hop
│   ├── simon/          # Simon Says
│   └── towerdefense/   # Tower Defense
└── .nojekyll
```

## Deploy

This site is served by GitHub Pages from the `main` branch root. Push to `main` and Pages redeploys automatically.
