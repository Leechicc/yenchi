# Codex Instructions

## Mission

Build the playable browser-game MVP defined in `GAME_SPEC.md`. Treat that document as the product contract. Deliver a complete vertical slice rather than a collection of disconnected demos.

## Working principles

1. Keep the implementation simple and dependency-free unless a dependency is clearly necessary.
2. Prefer plain HTML, CSS, JavaScript ES modules, Canvas 2D, and Web Audio.
3. Make focused changes. Do not add a backend, account system, multiplayer, analytics, ads, payments, or unrelated tooling.
4. Use original procedural/vector-like visuals. Do not copy characters, story, dialogue, screenshots, logos, music, or assets from the reference video or any commercial game.
5. All player-facing text must be Traditional Chinese. Code identifiers and technical documentation should be English.
6. Separate deterministic game-state logic from rendering and input handling so core rules are testable.
7. Preserve good performance on ordinary desktop and mobile browsers. Avoid unbounded entity creation and expensive per-frame allocations.
8. Make sensible product decisions without blocking on minor ambiguity. Record material assumptions in `README.md`.

## Required structure

A reasonable structure is:

```text
index.html
styles.css
src/
  main.js
  config.js
  core/
  entities/
  systems/
  ui/
tests/
  smoke.mjs
```

You may adjust this structure when a simpler design is demonstrably better.

## Required validation

Before finishing:

- Run syntax checks for every JavaScript module.
- Run the automated smoke test(s).
- Start a local static server and verify that the game loads without console errors.
- Exercise gathering, building, recruiting, night combat, enhancement selection, save/load, victory, defeat, restart, pause, keyboard input, pointer input, and responsive layout.
- Keep the repository free of generated binaries and vendored copyrighted assets.

## Definition of done

The task is done only when a first-time player can open the game, understand the objective, complete the core loop, reach either victory or defeat, restart, and continue from an autosave without editing code or using developer tools.

In the final report, summarize changed files, important design decisions, validation commands and results, remaining known limitations, and exact steps to run the game.
