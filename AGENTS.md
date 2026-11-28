# God's Eye View

A browser globe that shows live public data (aircraft, ships, satellites, earthquakes, traffic, cameras) with voice control; a public fork of `bilawalsidhu/gods-eye-view` that Kendrick runs.

- Words: `GLOSSARY.md`. Decisions: `docs/adr/`. Tracker and labels: `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`. Domain: `docs/agents/domain.md`.
- Check: `npm run format:check && npm run check:boundaries && npm test && npm run build`; narrow tests: `node --test src/<name>.test.mjs`. Setup and gates: `CONTRIBUTING.md`.
- Prove a change to the app, the server or the build: `.agents/skills/verify-gods-eye-view/SKILL.md`.
- Reviewing a community pull request: `.agents/skills/community-pr/SKILL.md`, `docs/MAINTAINER_WORKFLOW.md`.
- Component ownership and import boundaries: `docs/CODE-BOUNDARIES.md`, `docs/UI-OWNERSHIP.md`, `scripts/package-boundaries.json`.
- Current state and known issues: `docs/CURRENT-STATE.md`, `docs/KNOWN-ISSUES.md`. Security policy: `SECURITY.md`.

## Rules and their enforcers

| Rule | Enforced by |
| --- | --- |
| Use Node 24.14.x or 26.x. | `package.json` engines, `npm run doctor` |
| Imports follow the declared package exports and the boundary files. | `npm run check:boundaries` |
| Code follows the adopted formatting scope. | `npm run format:check` |
| A change to a published layer-state token follows the token allocation. | `npm run layer-token:check` |
| New world text labels use the world-overlay host; Cesium text labels are forbidden. | `docs/CODE-BOUNDARIES.md`, reviewers |

## Agent skills

### Issue tracker

GitHub Issues are disabled on `linkendr/gods-eye-view`. Work is tracked in `panopticorp-ai/AI-WORKSPACE` with the label `project:gods-eye-view`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) are `panopticorp-ai/AI-WORKSPACE`'s labels. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
