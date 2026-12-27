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

Game docs: `games/turnpike/README.md`, `games/turnpike/game.feedback.md`; playtest notes in
`games/turnpike/playtests/`. Maintainers: `AGENTS.md` (multiplayer invariants).

