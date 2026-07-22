# 🎃 Creepy Solitaire

**Haunted Solitaire — Halloween Edition**

A browser-based **Klondike Solitaire** game wrapped in a Halloween/horror visual style — dark theme, "Creepster" font, dripping blood, ghostly messages, and animations.

A fully client-side application — just open `index.html` in a browser. No server, no build step, no package installation.

---

## 1. Overview

`Creepy Solitaire` is a classic Klondike solitaire game with a Halloween theme. The project is self-contained and static — it requires no server, build step, or package installation.

The repo contains only 4 files, uploaded in a **single commit**, meaning there's no development history, branches, issues, or CI — typical of a quickly uploaded/generated learning or demo project.

---

## 2. File Structure

```
Creepy Solitaire/
├── index.html                  # All game logic (HTML + inline JS) — 1391 lines
├── styles.css                  # All styles and animations — 761 lines
├── halloween.jpg                # Decorative image
└── scary-happy-halloween.jpg    # Decorative image (shown between the deck and the foundations)
```

There's no `package.json`, no build tool (Webpack/Vite/etc.), no tests, no `.gitignore`, no LICENSE file.

The only external dependency is the Google Fonts CDN for the **Creepster** font:
```css
@import url('https://fonts.googleapis.com/css2?family=Creepster&display=swap');
```

---

## 3. Stack & Architecture

| Layer | Technology |
|---|---|
| Markup | Plain HTML5 |
| Styling | Plain CSS3 (custom properties, keyframe animations, media queries for responsiveness) |
| Logic | Vanilla JavaScript (ES6+), everything inside **one IIFE** (`(function(){ ... })()`) within a `<script>` tag in `index.html` |
| Persistence | `localStorage` (stats/scores, key `hauntedSolitaireStats`) |
| Rendering | Imperative DOM manipulation (`innerHTML`, `createElement`) — no framework (React/Vue/etc.) |

The entire game state lives in a single `gameState` object:
```js
let gameState = {
  deck: [], stock: [], waste: [],
  foundations: [[], [], [], []],
  tableau: [],
  selected: null,
  autoMove: false,
  isDarkMode: true,
  moveCount: 0,
  startTime: null
};
```

The architecture follows a simple "render on state change" model: every mutation of `gameState` is followed by a manual call to `render()`, which rebuilds the DOM for stock/waste/foundations/tableau from scratch (`renderStock`, `renderWaste`, `renderFoundations`, `renderTableau`).

---

## 4. Game Screens & UI Flow

1. **Intro Screen** (`#introScreen`) — start screen with buttons: Start, Instructions, Score.
2. **Instructions Modal** — explains the rules of Klondike.
3. **Scores Modal** — statistics (games played, games won, win rate) and a list of the last 50 results, sorted by move count/time.
4. **Halloween Facts Modal** — 20 fun Halloween facts, purely decorative content.
5. **Game Screen** (`#gameScreen`) — the actual board: stock, waste, 4 foundations, 7 tableau columns, move counter, and timer.

Navigation between screens is done via `classList` toggling of `.hidden`, with no router.

---

## 5. Game Logic (Klondike Rules)

- A standard 52-card deck (4 suits × 13 ranks), shuffled via Fisher–Yates (`utils.shuffle`).
- Deal: 7 tableau columns with an increasing number of cards (1..7), only the last card in each column is face-up — standard Klondike deal.
- **Foundations:** accept only Aces first, then ascending by suit (A→K).
- **Tableau:** builds down with alternating colors (red/black), can move sequences of cards at once (validated in `getMovingCards`).
- **Empty column:** accepts only a King (`K`).
- **Stock/Waste:** clicking the deck draws a card to the waste pile; when the deck runs out, it "recycles" from waste back into the stock (with the flavor message "The dead rise again...").
- Interaction is **click-to-select / click-to-move**, not drag-and-drop:
  - Clicking a card selects it (orange outline).
  - Clicking a destination attempts to move the selected card/sequence.
  - Clicking a face-down top card flips it.
- **Auto-move to foundation:** when a card is clicked, the game first tries to automatically move it to a foundation if valid (`tryAutoMoveToFoundation`) — as a built-in ease-of-play tweak, cards ranked ≤ 6 are auto-moved.
- **"Spirit Guide" (Hint) button:** `findHint()` searches in order: waste→foundation, tableau→foundation, tableau→tableau, and highlights the card with a yellow border + pulse animation for 3 seconds.
- **"Auto-Move" toggle button:** when enabled, automatically makes all possible moves to the foundations in a loop (capped at 50 moves to guard against infinite loops).
- **Win condition:** checks whether all 4 foundations have 13 cards each → shows a win overlay animation ("🎃 VICTORY! 🎃"), stops the timer, and records the result in `localStorage`.

---

## 6. Additional Features

- **Timer and move counter** — updated live (`setInterval`, 1s tick).
- **Dark/light mode** (`themeBtn`) — toggles CSS filters (`sepia`) and the gradient background; not a true light theme, more of a "lighter" version of the same dark theme.
- **Keyboard shortcuts:**
  - `Ctrl/Cmd+N` — new game
  - `H` — hint
  - `A` — toggle auto-move
  - `Escape` — deselect
  - `Space` — draw a card from the stock
- **Touch/swipe support for mobile devices** — swipe right draws a card, swipe left asks for a hint.
- **Persistent stats** in `localStorage`: number of games played, games won, win rate %, the last 50 results (date, moves, time, win/loss).
- **Atmospheric touches:** random "spooky" messages for various events (new game, card flip, successful move, victory, etc.) drawn from predefined arrays in `MESSAGES`.

---

## 7. Visual Style

- Dark, "horror" aesthetic: dark red/purple gradients, a "breathing" background (`@keyframes breathe`), floating particles (`@keyframes float`), flickering text (`flicker`, `ghostText`), a dripping "blood" animation on the stock pile (`.blood-drip`, `@keyframes drip`).
  All card backs show a static skull 💀 (`SPOOKY_SYMBOL`).
- The "Creepster" font is used for all text (horror style).
- Responsive: media queries at 768px and 480px for smaller card sizes and spacing on mobile devices.
- The modal windows (Instructions/Scores/Halloween Facts) use fade/scale-in animations.

---

## 8. How to Run

No build process needed:

1. Clone the repo:
   ```bash
   git clone https://github.com/rebelwithoutacause/Creepy-Solitaire.git
   ```
2. Open `Creepy Solitaire/index.html` directly in a browser (or serve it via a simple local server if you want the relative paths to the images/CSS to resolve correctly from `file://`).

No need for `npm install` or any dependency beyond an internet connection for Google Fonts.

---

## 9. Known Limitations / Potential Improvements

- **No drag-and-drop** — click-to-move interaction only.
- **No build/lint/test tooling** — all the JS lives in one large inline `<script>` block (>1000 lines).
- **No LICENSE file** — it's unclear under what license the code is published.
- **No achievements/undo/redo** — typical Klondike features like "undo last move" aren't implemented.
- The "auto-move up to rank 6 to the foundation" rule is a non-standard tweak that makes the game easier than classic Klondike (a deliberate design choice, but worth noting since it changes the difficulty).
