# Hardee's by the Turnpike 🍔🛣️

A port of the three.js page in [OperationTurnpike](https://github.com/GiantPandas/OperationTurnpike)
into **draum**, the AI-first game engine on three.js — same game, same songs, same neon.

**This repo is the canonical home of Hardee's by the Turnpike** — extracted from the studio repo
[GiantPandas/draum-net](https://github.com/GiantPandas/draum-net) on 2026-12-18; the studio repo
keeps a mirror of `games/turnpike/` until the extraction is proven. The engine/studio source of
truth stays there — engine updates reach this repo by re-vendoring (`npm run vendor-engine`,
`npm run sync`).

## Run it

Node.js 20.19+ and nothing else — zero npm dependencies:

```bash
npm run play       # builds dist-site/ and serves it; open the printed URL
npm run dev        # draum studio hot-dev for this game
```

## Gates

```bash
npm test           # unit tests (protocol + studio feature tests)
npm run check      # mp check + staleness gate
```

Game docs:
`npm run play` and `npm test` need nothing installed — the engine runtime is vendored
(`vendor/engine/`, pinned in its VERSION file). Building the engine/skap (for e2e-style gates or
studio work) is a one-time sequence — **skap builds BEFORE engine; `vendor-engine` is a ROOT
script**: `cd skap && npm install && npm run build` → `cd ../engine && npm install && npm run build`
→ root `npm run vendor-engine` → `npm run check` (ends `staleness: clean`).

Game docs: `games/turnpike/README.md`, `games/turnpike/game.feedback.md`; playtest notes in
`games/turnpike/playtests/`. Maintainers: `AGENTS.md` (multiplayer invariants).

