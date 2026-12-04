# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Local dev server (Vite)
npm run dev:vercel   # Local dev with Vercel emulation (for API routes)
npm run build        # TypeScript check + Vite production build
npm run preview      # Preview production build locally
```

No test runner is configured.

## Architecture

**Tech stack:** TypeScript + Three.js (3D rendering) + Rapier3D (WASM physics) + Vite, deployed to Vercel with serverless API functions backed by Upstash Redis.

### Frontend modules (`src/`)

- **`main.ts`** — Entry point and orchestrator (2,374 lines). Owns the game loop, UI state, throw lifecycle, scoring, history, and API calls. This is where all the pieces connect.
- **`physics.ts`** — Rapier3D integration. Creates the physics world (gravity 9.81), the box (14×16×14 inner dimensions), and dice (1×1×1, mass 3). Handles spawn layouts (`grid`, `line`, `pyramid`, `circle`, `corners`, `diamond`, `cluster`), throw impulses, and settling detection.
- **`visuals.ts`** — Three.js meshes. Dice use a glass-like red material (opacity 0.92, #b91c1c). Includes pip geometry, wooden box walls, velocity trail ribbon, and wall transparency based on camera angle.
- **`scene.ts`** — Three.js scene bootstrap: renderer, camera (position 30,20,30), lighting (ambient 0.35 + directional 0.8), shadow maps (PCF Soft), environment map, OrbitControls, fog, camera shake.
- **`particles.ts`** — Object-pooled collision particles (6 per collision event), with velocity damping and opacity fade.
- **`achievements.ts`** — 28 achievements (24 N-of-a-kind + 4 special), persisted to `localStorage`.

### Backend (`api/`)

Vercel serverless functions. All share Upstash Redis for storage. Key endpoints: `record-throws.ts` (batch), `stats.ts`, `leaderboard.ts`, `balance.ts`, `history.ts`, `name.ts`. Scoring logic shared via `scoring-utils.ts`.

`api/recalculate-stats.ts` has a 60-second Vercel function timeout (configured in `vercel.json`).

### Physics constants (match these when making changes)

- Gravity: `(0, -9.81, 0)`
- Box inner dimensions: 14×16×14
- Wall friction: `0.5`, restitution: `0.2`
- Dice: mass `3`, friction `0.5`, restitution `0.15`
- CCD enabled on dice

### Rapier WASM note

`@dimforge/rapier3d-compat` is excluded from Vite's `optimizeDeps` and must be initialized async before the physics world is created. The PWA Workbox cache allows up to 3MB to accommodate the WASM bundle.

### Deployment

Vercel auto-deploys on push to `main`. No CI configuration exists beyond Vercel's built-in pipeline.
