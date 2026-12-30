# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build step, no tests, no linter, no package.json. README and UI text are in Spanish.

## Running

Open `index.html` directly, or serve the folder (e.g. `python -m http.server` or `npx serve`) and open it in a browser. Verify changes manually in the browser.

## Architecture

Three files; `index.html` loads `style.css` and a single classic `<script src="game.js">` (no modules), so everything in `game.js` is global-scope under `'use strict'`.

- `index.html` defines the DOM that `game.js` looks up by id at load time: `board` (300x600 canvas = `COLS*BLOCK` x `ROWS*BLOCK`), `next-canvas`, `score`/`lines`/`level`, and the `overlay` (`overlay-title`, `overlay-score`, `restart-btn`). Renaming ids or resizing canvases requires matching changes in `game.js` constants (`COLS`, `ROWS`, `BLOCK`).
- `game.js` holds all state in module-level `let` variables (`board`, `current`, `next`, `score`, ...), reset in `init()`. Flow: `init()` -> `requestAnimationFrame(loop)`; `loop` accumulates `dropAccum` against `dropInterval` for gravity and calls `draw()` each frame. Piece placement goes `lockPiece()` -> `merge()` -> `clearLines()` -> `spawn()`; `spawn()` triggers `endGame()` if the new piece collides.
- Board cells and piece shape cells store a color index (1-7) into `COLORS`/`PIECES`; 0 is empty. Pieces are matrices rotated via `rotateCW`, with horizontal kicks `[0,-1,1,-2,2]` in `tryRotate`.
- Pause/game-over both use `cancelAnimationFrame(animId)` to stop the loop and the shared overlay element; unpausing restarts `loop` manually.
- Scoring: `LINE_SCORES[cleared] * level`; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`; soft drop +1/cell, hard drop +2/cell.
