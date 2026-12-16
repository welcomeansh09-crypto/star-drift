# 🚀 Star Drift

A fast, playable arcade space shooter that runs in any modern browser. Built with HTML5 Canvas and vanilla JavaScript, with no frameworks, no build step and no dependencies.

**Live demo:** https://welcomeansh09-crypto.github.io/star-drift/

<!-- Add a screenshot or GIF here, for example: ![Gameplay](docs/screenshot.png) -->

## Features

- Touch, mouse and keyboard controls, so it plays well on phones and desktops
- Auto-fire ship: focus on dodging and positioning
- Two enemy types: fast small blobs and tougher armored ones that take 4 hits
- Levels that increase enemy speed and spawn rate
- Triple-shot power-up dropped by defeated enemies
- 3 lives, brief invincibility after a hit, and haptic feedback on supported phones
- Particle explosions and a parallax star field
- Best score saved in the browser with `localStorage`
- Responsive canvas with dark mode support and safe-area handling for notched phones

## How to play

| Input | Action |
|---|---|
| Drag a finger or move the mouse | Fly the ship |
| Arrow keys or WASD | Fly the ship |
| Green diamond | Pick up for 8 seconds of triple shot |

Avoid colliding with enemies. Small enemies score 10 points, armored ones score 50, and the level goes up every 12 kills.

## Run locally

No installation is needed.

```bash
git clone https://github.com/welcomeansh09-crypto/star-drift.git
cd star-drift
# Open index.html in your browser, or serve it locally:
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your game goes live at `https://welcomeansh09-crypto.github.io/star-drift/`.

## How it works

- **Game loop:** `requestAnimationFrame` with a capped delta time, so movement stays smooth and consistent across frame rates.
- **Rendering:** a fixed logical resolution of 360×560 drawn to a canvas that scales with the device pixel ratio for sharp visuals.
- **Input:** Pointer Events handle touch and mouse in one code path, and a key map handles the keyboard.
- **Collisions:** circle-to-circle distance checks for bullets, enemies, power-ups and the player.
- **Difficulty:** spawn interval and enemy speed scale with the current level.
- **State:** a small state machine (`ready`, `play`, `over`) controls the overlay and the game loop.

## Project structure

```
star-drift/
├── index.html   # markup, styles and game code in one file
├── README.md
└── LICENSE
```

## Roadmap

- Sound effects and music
- Boss enemies every few levels
- More power-ups, such as a shield and a slow-motion pickup
- Online leaderboard
- Pause button and settings menu

## Tech stack

HTML5 Canvas, CSS, vanilla JavaScript (ES6).

## License

Released under the [MIT License](LICENSE).
