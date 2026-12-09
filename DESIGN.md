---
name: Ultimate Tic-Tac-Toe
description: The category standard, played straight. A clean board and a tidy right-hand panel.
colors:
  white-ground: "#ffffff"
  slate-ink: "#0f172a"
  slate-body: "#334155"
  slate-secondary: "#475569"
  slate-muted: "#64748b"
  slate-faint: "#94a3b8"
  hairline-strong: "#cbd5e1"
  hairline: "#e2e8f0"
  slate-surface: "#f1f5f9"
  slate-surface-soft: "#f8fafc"
  ui-blue: "#2563eb"
  ui-blue-deep: "#1d4ed8"
  ui-blue-press: "#1e40af"
  ui-blue-tint: "#eff6ff"
  o-red: "#dc2626"
  o-tint: "#fef2f2"
  success-green: "#15803d"
  success-text: "#166534"
  success-line: "#bbf7d0"
  success-fill: "#f0fdf4"
  danger-red: "#b91c1c"
  danger-line: "#fecaca"
typography:
  display:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "30px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "24px"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title-lg:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    letterSpacing: "-0.02em"
  title:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 650
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  title-sm:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 600
  body:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 600
  caption:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "12.5px"
    fontWeight: 400
    lineHeight: 1.45
  chip:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 600
  numeral:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontSize: "20px"
    fontWeight: 650
    fontFeature: "tnum"
rounded:
  cell: "4px"
  button: "6px"
  tile: "8px"
  card: "10px"
  modal: "12px"
  board: "16px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  2xl: "24px"
  3xl: "32px"
components:
  button:
    backgroundColor: "{colors.white-ground}"
    textColor: "{colors.slate-ink}"
    rounded: "{rounded.button}"
    padding: "0 14px"
    height: "36px"
  button-hover:
    backgroundColor: "{colors.slate-surface}"
  button-active:
    backgroundColor: "{colors.hairline}"
  button-primary:
    backgroundColor: "{colors.ui-blue}"
    textColor: "{colors.white-ground}"
    rounded: "{rounded.button}"
    padding: "0 14px"
    height: "36px"
  button-primary-hover:
    backgroundColor: "{colors.ui-blue-deep}"
  button-primary-active:
    backgroundColor: "{colors.ui-blue-press}"
  button-large:
    height: "44px"
    padding: "0 28px"
  chip:
    backgroundColor: "{colors.ui-blue-tint}"
    textColor: "{colors.ui-blue-deep}"
    typography: "{typography.chip}"
    rounded: "{rounded.pill}"
    padding: "4px 10px"
  difficulty-pill:
    backgroundColor: "{colors.slate-surface}"
    textColor: "{colors.slate-secondary}"
    rounded: "{rounded.pill}"
    padding: "2px 8px"
  card:
    backgroundColor: "{colors.white-ground}"
    rounded: "{rounded.card}"
    padding: "18px 20px"
  segmented-track:
    backgroundColor: "{colors.slate-surface}"
    rounded: "{rounded.tile}"
    padding: "3px"
  segmented-option:
    textColor: "{colors.slate-secondary}"
    rounded: "{rounded.button}"
    height: "32px"
  segmented-option-on:
    backgroundColor: "{colors.white-ground}"
    textColor: "{colors.slate-ink}"
  mode-option:
    backgroundColor: "{colors.white-ground}"
    padding: "14px 20px 14px 52px"
  mode-option-hover:
    backgroundColor: "{colors.slate-surface-soft}"
  mode-option-selected:
    backgroundColor: "{colors.ui-blue-tint}"
  list-item:
    backgroundColor: "{colors.white-ground}"
    rounded: "{rounded.tile}"
    padding: "10px 12px"
  list-item-selected:
    backgroundColor: "{colors.ui-blue-tint}"
  small-board:
    backgroundColor: "{colors.slate-surface}"
    rounded: "{rounded.tile}"
    padding: "7px"
  cell:
    backgroundColor: "{colors.white-ground}"
    rounded: "{rounded.cell}"
  cell-last-move:
    backgroundColor: "{colors.hairline}"
  cell-idle:
    backgroundColor: "{colors.slate-surface-soft}"
  toast:
    backgroundColor: "{colors.slate-ink}"
    textColor: "{colors.white-ground}"
    rounded: "{rounded.card}"
    padding: "8px 8px 8px 16px"
  modal:
    backgroundColor: "{colors.white-ground}"
    rounded: "{rounded.modal}"
    padding: "28px"
---

# Design System: Ultimate Tic-Tac-Toe

## Overview

**Creative North Star: "The Category Standard, Played Straight"**

This system looks like the best puzzle and chess sites: a white page, a clean board, and a tidy panel beside it. The quality bar is NYT Games and Chess.com. The craft is in the restraint and in the precision of the board's state language, not in decoration. The page has no serif display type, no paper texture, no glow, and no ironic quirk.

Density is moderate. The board takes as much height as the screen allows (up to 640px square). A 340px panel sits to its right on desktop and below the status card on phones. Every surface is flat white or pale slate, divided by 1px hairlines. Colour is spent on meaning. Slate ink and red belong to the two players. One blue belongs to the interface.

The board tells the player what to do without words. One solid ring in the mover's colour means "play here". Open boards that cannot be played this turn step back. A dashed outline previews where a move sends the opponent. The last move is a quiet fill. Motion follows a pen. Marks draw in stroke by stroke, a claimed board's large mark draws in, the ring arrives after the mark, and a win line crosses the big board before the end card slides open.

**Key Characteristics:**
- Light only, on a white ground.
- System UI type, with tabular numbers for counts.
- Flat surfaces with 1px slate hairlines. Shadows only on floating layers.
- Two player colours on the board, one blue for the interface.
- A strict board state language: ring, step back, dashed preview, quiet fill.
- Motion that draws marks like a pen and never blocks play.

## Colors

The palette is cool slate neutrals with two player inks and a single interface blue.

### Primary
- **Interface Blue** (ui-blue): The only interface accent. It is used for the primary button, the selected radio dot, the selected puzzle border, and the keyboard focus ring. **Deep Interface Blue** (ui-blue-deep) is used for chip text, links, and the primary button's hover state. **Blue Wash** (ui-blue-tint) fills chips and selected menu and list rows.

### Secondary
- **Slate Ink** (slate-ink): Body text, headings, and the X mark. It also fills the toast.
- **Signal Red** (o-red): The O mark, O's ring, and O's win line. **Red Wash** (o-tint) tints a small board when it is O's turn to play there.

### Neutral
- **White Ground** (white-ground): The page, cards, cells, and buttons.
- **Slate Surface** (slate-surface): Small-board tiles, segmented-control tracks, button hover, and the difficulty pill.
- **Soft Slate Surface** (slate-surface-soft): Cells of boards that step back, won-board cells, and row hover.
- **Hairline** (hairline): Card borders, dividers, and the top bar rule. It is also the last-move fill and X's board tint.
- **Strong Hairline** (hairline-strong): Outlined button borders and the unselected radio ring.
- **Faint Slate** (slate-faint): The dashed destination outline, the tie bar, and disabled button text. It is never used for readable text.
- **Muted Slate** (slate-muted): Secondary text on white (4.8:1).
- **Secondary Slate** (slate-secondary): Secondary text on tinted fills, where muted slate would fall below 4.5:1. It is also used for unselected segmented options.
- **Body Slate** (slate-body): Long-form text in the rules dialog and hint feedback.

### Status
- **Success Green** (success-green, success-text, success-line, success-fill): The solved check mark and correct-answer feedback.
- **Danger Red** (danger-red, danger-line, o-tint fill): Wrong-answer feedback in the puzzle panel only.

### Named Rules
**The Two Inks Rule.** The board carries only X ink (slate-ink) and O red (o-red), plus neutral slates. Interface blue never appears on the board. The one exception is the keyboard focus ring, which sits inside the focused cell.

**The Mover's Colour Rule.** The ring that marks where a player may move takes that player's colour: slate ink for X, red for O. Whose turn it is lives on the board, not only in the panel.

**The Tint Contrast Rule.** Grey text that sits on a tinted fill uses secondary slate, not muted slate, so it keeps 4.5:1 contrast.

## Typography

**Display Font:** system-ui (with -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif)
**Body Font:** the same system stack
**Label/Mono Font:** none. Numbers use tabular figures from the same stack.

**Character:** One native sans in several weights. Headings get weight (600 to 700) and slight negative tracking. Body text stays at 400. The type reads like the device's own interface, which keeps attention on the board.

### Hierarchy
- **Display** (700, 30px, 1.15, -0.02em): The menu title only. It drops to 26px on phones.
- **Headline** (650, 24px, 1.2, -0.02em): The turn line in the status card, for example "X to move". It drops to 20px on phones.
- **Title Large** (700, 22px, -0.02em): The rules dialog heading.
- **Title** (650, 18px, 1.25, -0.01em): The puzzle name in the puzzle panel.
- **Title Small** (600, 15px): The brand name in the top bar and the menu option names.
- **Body** (400, 14px, 1.45): Default text. Rules prose uses 1.6 line height. The menu lede is limited to 56ch.
- **Label** (600, 13px): Card titles such as "Boards won" and "Key", and option-group names. They are sentence case and in muted slate when they title a card.
- **Caption** (400, 12.5px, 1.45): Move number, option tips, and puzzle descriptions, in muted slate.
- **Chip** (600, 12px): Mode chip and difficulty pill (the pill is 11px).
- **Numeral** (650, 20px, tabular): Board-won counts. The move number also uses tabular figures.

### Named Rules
**The Native Type Rule.** Use the system UI stack for everything. Do not load a web font, and do not add a serif display face.

**The Sentence Case Rule.** Headings, labels, and buttons are written in sentence case. The only text transform in the system capitalizes the difficulty pill's single word.

## Layout

The game and puzzle views use a two-column grid on desktop. The board is on the left. Its size is `clamp(280px, 100dvh - 144px, 640px)`, so it is as large as fits under the top bar. The 340px panel is on the right, with a 32px gap. The panel stacks the status card, a row of three equal buttons (Undo, Restart, Menu), and then the side cards, with 12px between them. The page width equals board plus gap plus panel, plus 24px of side padding. It is centred under a 56px top bar with a hairline rule.

The menu is a single 760px column. It holds the title and lede, a bordered list of three mode options, an options card laid out as an auto-fit grid (200px minimum columns), and a right-aligned Start button.

Inside the board, small boards sit 12px apart, and cells sit 4px apart inside a 7px tile padding. On phones these drop to 6px, 2px, and 4px.

**Responsive behaviour.** At 960px or narrower in portrait orientation, or at 640px or narrower in any orientation, the layout becomes one column. The order is status card, board, control buttons, then side cards. Short landscape screens keep two columns so the board stays in view. At 640px and below, the top bar is 52px, side padding is 12px, all buttons are at least 44px tall, segmented options are 40px tall, and the Start button becomes a full-width sticky bar at the bottom of the screen.

The spacing rhythm uses 4, 8, 12, 16, 20, 24, and 32px steps.

## Elevation & Depth

The system is flat. Depth comes from tonal layers: white cells sit on slate-100 tiles, which sit on the white page. Hairlines divide cards. Shadows appear only on layers that float above the page: the toast and the rules dialog. A very small lift marks the selected segmented option. Board rings are drawn with `box-shadow` spread and zero blur, so they read as solid lines, not as elevation.

### Shadow Vocabulary
- **Floating layer** (`box-shadow: 0 12px 32px rgba(15, 23, 42, 0.14), 0 2px 6px rgba(15, 23, 42, 0.06)`): The toast and the rules dialog.
- **Selected segment** (`box-shadow: 0 1px 2px rgba(15, 23, 42, 0.12), 0 0 0 1px rgba(15, 23, 42, 0.04)`): The chosen option in a segmented control.
- **Board ring** (`box-shadow: 0 0 0 3px <mover colour>`, 2px on phones): The single playable small board. When any board is open, the whole big board takes an inset 2px ring instead.

### Named Rules
**The Flat Page Rule.** Cards, buttons, and boards have no shadow. Only floating layers (toast, dialog) cast one.

**The Zero Blur Rule.** Rings on the board are solid spreads with no blur. Nothing on the board glows.

## Shapes

Corners grow with the size of the object. Cells are 4px. Buttons and segmented options are 6px. Small-board tiles, segmented tracks, puzzle rows, and feedback boxes are 8px. Cards and the toast are 10px. The rules dialog is 12px. The big board's ring area is 16px. Chips and pills are fully round. Borders are always 1px hairlines, except on the board, where rings are 2 to 3px and the destination outline is a 2px dash. Marks are drawn as rounded-cap strokes on a 24-unit grid: X is two diagonals and O is a circle of radius 7. A tie is a short rounded bar.

## Components

### Buttons
Outlined, compact, and quiet, like the controls in a chess client.
- **Shape:** Gently rounded (6px), 36px tall, 14px side padding, weight 500.
- **Default:** White fill, strong-hairline border, slate-ink text. Hover fills slate surface. Press fills hairline.
- **Primary:** Interface blue fill and border with white text. Hover uses deep blue, and press uses the darker press blue. There is one primary action per view: Start game, Play again, or Next puzzle.
- **Large:** 44px tall, 15px text. Used for Start game (with 28px padding) and the end-card actions.
- **Disabled:** Faint slate text on white with a hairline border.
- **Focus:** A 2px interface-blue outline with a 2px offset, shared by every focusable element. On the dark toast the ring turns white.
- **Text link:** Deep-blue text, 13px, weight 500, with an underline at 35% opacity that becomes solid on hover.

### Chips
- **Mode chip:** Blue wash fill, deep-blue text, 12px semibold, pill shape. It names the mode, for example "Directed · 2 players" or "Puzzle".
- **Difficulty pill:** Slate surface fill, secondary-slate text, 11px semibold, pill shape.

### Cards / Containers
- **Corner Style:** 10px.
- **Background:** White.
- **Shadow Strategy:** None (see The Flat Page Rule).
- **Border:** 1px hairline.
- **Internal Padding:** 18px by 20px, and 14px by 16px on phones.
- **Title:** A label-size, muted heading that names the card's content.

### Segmented control
A slate-surface track (8px radius, 3px padding) holds equal options. Unselected options are transparent with secondary-slate text. The selected option is white with ink text and the small selected-segment shadow. A caption-size tip in muted slate sits below the control.

### Mode list (menu)
The three modes sit in one bordered, 10px-radius box, divided by hairlines. Each row has an 18px radio dot at the left. It shows a strong-hairline ring when unselected and a 5px blue inset when selected. Hover fills soft slate. The selected row fills blue wash.

### Puzzle list
Rows are white with a hairline border and 8px radius. Hover fills soft slate and strengthens the border. The selected row fills blue wash with a blue border. Solved rows show a green check before the title.

### Feedback box
An 8px-radius box with a 1px border, 13px text. Correct feedback uses the success fill, line, and text. Wrong feedback uses the red wash, danger line, and danger red. Hint feedback uses slate surface, hairline, and body slate.

### Toast
A slate-ink bar with white text (13.5px), 10px radius, floating-layer shadow, fixed 24px above the bottom edge. Its button is outlined in translucent white. On phones in the menu, it sits in the page flow above the Start button instead of floating.

### Rules dialog
A white 12px-radius panel up to 560px wide, 28px padding (20px on phones), with the floating-layer shadow over a 45% slate-ink backdrop. The Close button is a default button in the top-right corner.

### The Board (signature component)
The board is the system's signature. Its state language is fixed.
- **Small board:** A slate-surface tile of nine white cells.
- **Play here:** The one playable small board gets a solid 3px ring in the mover's colour, and its tile takes the mover's tint (hairline for X, red wash for O). When the player may play on any open board, the whole big board gets an inset 2px ring in the mover's colour instead of ringing every board.
- **Step back:** Open boards that cannot be played this turn use soft-slate cells and show their marks at 40% opacity.
- **Destination preview:** A 2px dashed faint-slate outline, 5px outside the tile, shows where the hovered move would send the opponent. When the move would free the opponent to play anywhere, every open board gets the dashed outline.
- **Last move:** A quiet hairline fill on the cell. Its mark stays at full strength even inside a board that steps back.
- **Hover ghost:** On pointer devices, an empty playable cell shows a faint ghost of the mover's mark (about 30% opacity) on a soft-slate fill.
- **Won board:** Its cells fade to soft slate with marks at 16% (the winning line at 32%). A large mark at 74% of the tile claims it. A tied board shows a short faint-slate bar.
- **Game end:** A rounded win line in the winner's colour, with a white halo, crosses the big board. Boards off the line fade to 42%.
- **Puzzle hint:** The hinted cell gets a 2px inset ring in the mover's colour and a ghost mark, and it pulses once.
- **Marks:** X and O are stroked at 2.4 units on a 24-unit grid with round caps, in slate ink and red.

**Motion.** Motion follows a pen and never makes the player wait. A new mark draws in (X 120ms per stroke with the second stroke starting at 100ms, O 240ms) on `cubic-bezier(.3, 0, .2, 1)`. A claimed board's large mark fades in over 350ms and draws in over 340ms. The ring arrives over 260ms on `cubic-bezier(.16, 1, .3, 1)` after a 140ms delay, so it lands after the mark. At game end the win line draws for 640ms after 420ms, the other boards step back at 600ms, and the end card's slot opens at 560ms and the card fades up 6px at 640ms. State colour changes take 0.12 to 0.2s ease. With reduced motion, marks and lines appear whole with a short fade, and nothing moves.

## Do's and Don'ts

### Do:
- **Do** keep the page light only, on a white ground.
- **Do** keep interface blue for chips, primary buttons, links, selection, and focus, and nowhere else.
- **Do** draw the board in slate ink for X and red for O, with slate neutrals for everything else.
- **Do** mark "play here" with exactly one solid ring in the mover's colour: on the single playable small board, or around the whole big board when any open board is allowed.
- **Do** let unplayable open boards step back with soft-slate cells and marks at 40%.
- **Do** use a dashed faint-slate outline only to preview where a move sends the opponent.
- **Do** show the last move as a quiet hairline fill, never as an outline.
- **Do** use the system UI type stack and tabular numbers for counts.
- **Do** keep cards flat with 1px hairlines, and keep shadows for the toast and dialog.
- **Do** keep touch targets at 44px or taller on phones.
- **Do** give every animation a reduced-motion version that fades without movement.

### Don't:
- **Don't** put interface blue on the board, except the keyboard focus ring inside a cell.
- **Don't** add a dark theme.
- **Don't** use a serif display face, paper texture, glow, or ironic decoration.
- **Don't** ring more than one place at a time to say "play here".
- **Don't** use muted slate for text on a tinted fill. Use secondary slate.
- **Don't** use faint slate for readable text.
- **Don't** add blur to rings on the board.
- **Don't** make players wait for an animation before they can play.
