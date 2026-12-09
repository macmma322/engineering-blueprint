# Changelog

## 2026-12-01 — Closeout reconciliation and automated checks

- Reconciled published release history after PR #1 (`e1ee204`) and PR #2 (`f78799f`) merged to `main`.
- Clarified the boundary between public reusable guidance, native provider configuration, optional external capabilities, verified automation, and private workstation recovery in `README.md`.
- Aligned `CAPABILITIES.bg.md` with exact pinned manager versions (`skills@1.9.1`, `skillfish@1.0.39`) and license notes (`MIT`, `AGPL-3.0`).
- Added a lightweight, zero-dependency validation script (`scripts/validate_blueprint.py`) and GitHub Actions workflow checking `MANIFEST.example.json`, local Markdown links, license presence, and secret/path leakage.

## v2.1 — Skill manager guide (PR #2, merged at `f78799f`)

- Added `MANAGERS.md` documenting Vercel Skills `1.9.1` and Skillfish `1.0.39`.
- Documented commit-pinned skill sources, project lockfiles, dry-run restore, and the unpinned convenience boundary.

## v2.0 — Provider-neutral blueprint (PR #1, merged at `e1ee204`)

- Added optional provider-neutral profiles (`PROFILES.md`) for architecture, design, UX, motion, security, lifecycle, and learning.
- Added generic new-project, adoption, resume, and closeout workflows (`WORKFLOWS.md`).
- Added thin example adapters for `AGENTS.example.md` and `GEMINI.example.md`.
- Added curated capability starting points (`CAPABILITIES.md`, `CAPABILITIES.bg.md`) and a sanitized capability manifest example (`MANIFEST.example.json`).
- Kept the portable `CLAUDE.md`, bilingual setup guides, MIT license, and portfolio links intact.
