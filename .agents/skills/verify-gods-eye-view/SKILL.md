---
name: verify-gods-eye-view
description: Verify God's Eye View (the Vite browser globe) by building it, running its unit and tracking tests, and driving the built app through its headless `scripts/qa-*.mjs` harnesses. Use to prove a change to `src/`, `server/` or the build.
---

# Verify God's Eye View

The app is a Vite browser build with local data-provider APIs. Commands come from `CONTRIBUTING.md` and `package.json`; run all of them from the repository root with Node 24.14.x or 26.x.

1. `npm ci && npm run doctor` (setup policy check).
2. `npm run format:check && npm run check:boundaries`.
3. `npm test`: the unit tests. For one file, `node --test src/<name>.test.mjs`.
4. `npm run build`, then `npm run preview` (serves the built frontend and the data-provider APIs; it needs no keys).
5. With the server on `http://localhost:4173`: `npm run test:track` (tracking invariants), then the harness for the area you changed: `scripts/qa-*.mjs` (for example `node scripts/qa-application.mjs`, `node scripts/qa-camera-controls.mjs`). Manual field scenarios: `TESTING.md`.

The proof is the exit status of each step and, for a `qa-*` harness, the report it writes. A headless Chromium run uses SwiftShader, so its pixels are relative evidence only (`TESTING.md`): never judge a visual change from them alone.
