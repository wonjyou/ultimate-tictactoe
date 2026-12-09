---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Game screen (index.html: game, puzzle, menu, rules dialog, end card, toasts)

Mode: Operate. Casual players who arrive by a link; a phone passed between friends and a laptop played alone matter equally. The job is to play a round. Success: within seconds the player is making moves and knows why they were sent to a board.

Constraints: single index.html, no build step, no outside resources. Game logic, AI engine, features, keyboard and screen-reader behavior stay. Light only. Menu uses a plain title. Blue is for UI only (chips, primary buttons, links, focus); the board carries only X and O colors.

Quality bar: NYT Games and Chess.com.

## Direction contract

THESIS: The category standard, played straight. A clean board and a tidy right-hand panel, the way the best puzzle and chess sites do it. It refuses decoration: no serif display, no paper, no glow, no ironic quirk.

OWN-WORLD: White ground. Slate ink #0f172a for text and X, red #dc2626 for O, one blue #2563eb for UI chips and the primary action, slate-100 #f1f5f9 surfaces, slate-200 #e2e8f0 hairlines. System UI type, tabular numbers. Rounded 8px cards with 1px hairlines, outlined 36px buttons, pill chips. Small boards are slate-100 tiles of white cells.

STORY: The player sees the board, sees one ring in the mover's color, reads "O to move" and why, and plays. The panel answers who, where, and the score without hunting.

FIRST VIEWPORT: Thin top bar with the name and "How to play". Board on the left at up to 640px square. Right panel, 340px: status card (mode chip, move number, large "X to move", reason line), three equal buttons Undo / Restart / Menu, first-visit note, scores card, key card. Phone: status card above the board, buttons and cards below.

FORM: The canon card (category standard), chosen by the user over the dealt hand. seed:f2ae74f93cef57ea. Signature interaction: hovering a playable cell shows a faint ghost of the mover's mark and dashes the board it sends the opponent to. Motion grammar: pen-stroke marks, the claimed board's mark drawing in, the ring arriving after the mark, the win line across the big board, then the end card sliding open.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
