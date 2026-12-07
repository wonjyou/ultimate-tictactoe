# Ultimate Tic-Tac-Toe

A single-file web implementation of Ultimate Tic-Tac-Toe — the nested version of the classic game where you win small boards to claim squares on a larger meta-board.

![Game screenshot](screenshot.png)

## Play

Open `index.html` in any modern browser. No build step, no dependencies beyond two Google Fonts (Inter and Instrument Serif).

## Features

- **Two rule sets**
  - *Directed Play* (standard) — your move's cell position decides which small board your opponent plays in next.
  - *Free Play* — any open small board is playable on every turn.
- **Three game modes**
  - Human vs Human (pass-and-play)
  - Human vs AI (Easy, Medium, Hard — the hard AI uses depth-5 minimax with alpha-beta pruning)
  - Puzzle mode — nine hand-crafted positions
- **Puzzle tiers**
  - Easy / Medium — find the single winning move
  - Hard — multi-move fork sequences (2–3 moves)
  - Expert — a four-move composition spanning two small boards
- **Minimal, responsive design** — light theme, serif accents, works on phones

## Win conditions

### Directed and Free Play share the objective
Win three claimed meta squares in a row, column, or diagonal.

### Tiebreak (Free Play and endgame)
If every small board is decided and no three-in-a-row was ever formed on the meta-board, the player with the most claimed squares wins. Equal counts are a draw.

## Project layout

```
.
├── index.html   # the whole game: HTML, CSS, JS, puzzles
└── README.md
```

Everything lives in one file so it can be dropped into any static host.

## Hosting on GitHub Pages

1. Settings → Pages → Build and deployment → Source: *Deploy from a branch*.
2. Branch: `main`, folder: `/ (root)`.
3. Save. The game will be served at `https://<user>.github.io/<repo>/`.

## License

MIT.
