# muse-games

A small collection of browser games. Each game is a single self-contained
`index.html` — no build step or dependencies, just open it in a browser.

## Games

| Game | Folder | Description | Controls |
| --- | --- | --- | --- |
| Crossy Road | [`crossy-road/`](crossy-road/index.html) | Endless hopper: dodge traffic, ride logs, duck trains and don't stop — the eagle is watching. | Arrow keys / WASD or Space to hop, `R` to restart. Swipe / tap on mobile. |
| Monument Valley | [`monument-valley/`](monument-valley/index.html) | A tiny tribute: walk impossible architecture by dragging pillars and spinning rings to bend the world. | Tap a glowing tile to walk. Drag pillars and spin rings. |
| Subway Surfers | [`subway-surfers/`](subway-surfers/index.html) | Endless runner: dash the rails, dodge the trains, grab the coins and power-ups. | `←` / `→` switch lane, `↑` / Space jump, `↓` roll. Swipe on mobile. |

## Running

Open a game's `index.html` directly in a browser, or serve the repo locally:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/crossy-road/
#                 http://localhost:8000/monument-valley/
#                 http://localhost:8000/subway-surfers/
```

## Structure

```
muse-games/
├── crossy-road/
│   └── index.html
├── monument-valley/
│   └── index.html
├── subway-surfers/
│   └── index.html
├── README.md
└── .gitignore
```
