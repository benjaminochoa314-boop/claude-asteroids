# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas and ES6+. No dependencies, bundler or `package.json`; all game logic lives in `game.js`, loaded by a classic `<script>` tag in `index.html`.

## Commands

Open `index.html` directly in a browser, or serve it:

```bash
npx serve .        # http://localhost:3000
```

There is no build step, linter or test suite. `node --check game.js` catches syntax errors; behavior has to be verified by playing in the browser.

## Architecture

`game.js` is one global scope, divided by `// ── Section ──` banners: input, utils, entity classes (`Bullet`, `Asteroid`, `GunPickup`, `Ship`, `Particle`), game state, update, draw, loop.

- **Loop**: `requestAnimationFrame` → `update(dt)` → `draw()`. `dt` is in seconds, capped at 0.05.
- **State**: module-level `let` variables, reset by `initGame()`. `state` is `'playing' | 'dead' | 'gameover'`, and each branch of `update()` chooses which entity arrays keep moving. In `'dead'`, bullets are frozen but still drawn.
- **Entities**: each has `update(dt)` and `draw()`. Removal is by setting `dead = true` and filtering the array afterwards. Asteroids spawned by `split()` are collected separately and appended after the collision loop.
- **Asteroid sizes**: `size` 1–3 indexes the parallel tables `RADII`, `SPEEDS` and `POINTS` (index 0 is unused).
- **Levels**: clearing all asteroids calls `nextLevel()` in the same frame, which wipes bullets and particles and resets the ship.
- **Input**: `keys` holds held state (rotation, thrust); `pressed(code)` consumes a one-shot press (shooting, restart). A press stays latched until consumed, so Space tapped during `'dead'` fires on respawn.
- **Space**: `wrap()` makes the ship, bullets and asteroids toroidal. Particles don't wrap, and `dist()` ignores wrapping, so collisions don't register across edges.
- **Physics**: ship `DRAG` is applied per frame rather than scaled by `dt`, so handling varies with frame rate.
- **Canvas size**: 800×600 is set both in `index.html` and as `W`/`H` in `game.js`.

## Conventions

- Code comments, on-screen text and the README are in Spanish; identifiers are in English.
- The README's controls and scoring tables mirror the code (`Ship`, `POINTS`), so update them together. Its game description still mentions power-ups and a shooting star, which were removed from the code.
