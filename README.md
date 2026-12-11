# Flappy Bird

A tiny, dependency-free Flappy Bird clone that runs entirely in the browser.

**Play it here:** https://markas74.github.io/A/

## Controls

| Action | Input |
| --- | --- |
| Flap / start | Tap, click, `Space`, `↑`, or `W` |
| Restart | Tap/click after crashing |
| Mute | Speaker button or `M` |
| Pause | Switch tabs or click away |

## Features

- Smooth canvas rendering with a parallax sky, hills, and scrolling ground
- Responsive layout that works on phones and desktops
- Increasing speed and tighter pipe gaps as your score grows
- Locally saved best score (`localStorage`)
- Procedural sound effects with a mute toggle
- Pause on tab switch, plus a game-over panel with score and best

## Run locally

No build step or dependencies. Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

The site is served by GitHub Pages from the `main` branch root. Push to `main` and
Pages redeploys automatically.
