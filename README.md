# muse-games

A small collection of browser games. Each game is a single self-contained
`index.html` — no build step or dependencies, just open it in a browser.

**Live site:** https://tbukuai-coder.github.io/muse-games/

## Games

| Game | Folder | Description | Controls |
| --- | --- | --- | --- |
| Crossy Road | [`crossy-road/`](crossy-road/index.html) | Endless hopper: dodge traffic, ride logs, duck trains and don't stop — the eagle is watching. | Arrow keys / WASD or Space to hop, `R` to restart. Swipe / tap on mobile. |
| Monument Valley | [`monument-valley/`](monument-valley/index.html) | A tiny tribute: walk impossible architecture by dragging pillars and spinning rings to bend the world. | Tap a glowing tile to walk. Drag pillars and spin rings. |
| Subway Surfers | [`subway-surfers/`](subway-surfers/index.html) | Endless runner: dash the rails, dodge the trains, grab the coins and power-ups. | `←` / `→` switch lane, `↑` / Space jump, `↓` roll. Swipe on mobile. |
| Snake 3D | [`snake-3d/`](snake-3d/index.html) | The classic snake in 3D (Three.js): gobble orbs, grow longer, and don't bite yourself. | Arrow keys / WASD steer, Space pause, `R` restart. Swipe on mobile. |
| Space Invaders 3D | [`space-invaders-3d/`](space-invaders-3d/index.html) | Defend Earth in 3D (Three.js): blast the descending invader fleet, shelter behind shields, and don't let them land. | `←` / `→` move, Space fire, `P` pause, `R` restart. Drag / touch buttons on mobile. |
| Breakout 3D | [`breakout-3d/`](breakout-3d/index.html) | Smash the 3D brick wall (Three.js): ricochet the ball, grab power-ups (wide paddle, multi-ball, slow-mo, extra life), and clear wave after wave. | `←` / `→` or mouse move, Space/click launch, `P` pause, `R` restart. Touch supported. |

## Running

Open a game's `index.html` directly in a browser, or serve the repo locally:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/crossy-road/
#                 http://localhost:8000/monument-valley/
#                 http://localhost:8000/subway-surfers/
#                 http://localhost:8000/snake-3d/
#                 http://localhost:8000/space-invaders-3d/
#                 http://localhost:8000/breakout-3d/
```

## Structure

```
muse-games/
├── index.html                  # Landing page (GitHub Pages root)
├── crossy-road/
│   └── index.html
├── monument-valley/
│   └── index.html
├── subway-surfers/
│   └── index.html
├── snake-3d/
│   └── index.html
├── space-invaders-3d/
│   └── index.html
├── breakout-3d/
│   └── index.html
├── .nojekyll                   # Serve files as-is on GitHub Pages
├── README.md
└── .gitignore
```

## GitHub Pages

Live at https://tbukuai-coder.github.io/muse-games/

Deployed by the `.github/workflows/pages.yml` GitHub Actions workflow
on every push to `main`.
