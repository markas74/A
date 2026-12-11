# Mini Arcade

A small, dependency-free browser game hub that runs entirely on GitHub Pages.

**Play it here:** https://markas74.github.io/A/

## Games

- **Flappy Bird** (`/games/flappy/`) - Tap/space to flap through pipes.
- **Snake** (`/games/snake/`) - Arrow keys/WASD/swipe to eat apples and grow.
- **2048** (`/games/2048/`) - Arrow keys/WASD/swipe to merge tiles.
- **Pong** (`/games/pong/`) - Mouse/touch/keyboard paddle vs CPU.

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
│   └── pong/           # Pong
└── .nojekyll
```

## Deploy

This site is served by GitHub Pages from the `main` branch root. Push to `main` and Pages redeploys automatically.
