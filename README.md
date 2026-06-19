# Neon Snake

A small, self-contained neon-styled Snake game that runs entirely in the browser — no build step, no dependencies. Everything lives in a single [`index.html`](index.html).

![A neon green snake chasing pink orbs on a dark grid.](https://img.shields.io/badge/play-in%20browser-39ff14)

## Play

Open `index.html` in any modern browser:

- **Double-click** the file, or
- Serve the folder and visit it, e.g.:

  ```sh
  python -m http.server 8000
  # then open http://localhost:8000
  ```

## Controls

| Key | Action |
| --- | --- |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> or <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Move the snake |
| <kbd>Space</kbd> / click | Start, pause, and resume |

## How it works

- Eat the pink orbs to grow and score a point each.
- The snake **speeds up** as your score climbs, so longer runs get harder.
- The game ends if you hit a wall or bite yourself.
- Your **best score is saved** in the browser via `localStorage`, so it persists between sessions.

## License

No license specified yet — add one if you plan to share or reuse this.
