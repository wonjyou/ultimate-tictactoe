# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Casual players — someone who finds the game through a shared link, a portfolio, or a friend telling them about it, and plays a round or two. They may be new to Ultimate Tic-Tac-Toe or know it from paper. The jobs are: start a game instantly with a friend on the same device, play a quick round against the AI, or try the puzzles when curious.

## Product Purpose

Make Ultimate Tic-Tac-Toe worth playing in a browser. A complete, link-shareable version of the nested game with pass-and-play, a real AI opponent, and a small set of hand-crafted puzzles, where the craft of the thing is the reason to stay a round longer than the rules alone would earn.

## Positioning

The most elegantly made Ultimate Tic-Tac-Toe on the web. Most implementations read as student exercises or contest entries; this one is composed like a product — type, color, rhythm, and interaction treated as deliberate choices, not defaults.

## Capabilities and Constraints

- **Game modes:** Human vs Human (pass-and-play on one device), Human vs AI (three difficulty tiers; Hard uses depth-5 minimax with alpha-beta pruning), Puzzle mode.
- **Rule sets:** Directed Play (standard — your move's cell position decides the opponent's next small board) and Free Play (any open small board is playable on every turn).
- **Puzzles:** 9 hand-crafted positions across four difficulty tiers (easy, medium, hard, expert); the hardest spans multiple forced moves across small boards.
- **Undo:** last move only.
- **Rules page:** covers Directed and Free Play, with win conditions and the squares-won tiebreak.
- **Hard requirements to preserve across a redesign:**
  - Single-file `index.html` — no build step, no dependencies beyond web fonts; droppable onto any static host.
  - Responsive and playable on a phone.
  - All current functionality kept: three game modes, both rule sets, puzzle mode, undo, rules.

## Brand Commitments

None currently binding. The site is published under the author's GitHub Pages at `wonjyou.github.io/ultimate-tictactoe/` and is open-source (MIT); no logo, name lockup, or voice guide exists.

## Evidence on Hand

- `index.html` — the current implementation (incumbent visual world, to be used as evidence and anti-reference for the redesign, not preserved).
- `screenshot.jpg` — current README screenshot.
- `README.md` — project overview and feature list.
- `LICENSE` — MIT.

## Product Principles

1. **Instant to play.** No setup, no account, no modal between "I arrived" and "the first move." A link is a game.
2. **Rules fade, play stays.** New players can start Human-vs-Human and figure it out as they go; teaching screens are a side-door, not a gate.
3. **The craft is the reason.** On a saturated genre, the one thing we actually own is how carefully this one is made. Every surface earns its restraint.
4. **A single file, by choice.** Scope is deliberate — the project proves what a serious page can be at one file, not what it could be with a framework.
