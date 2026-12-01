# Local-First Engineering Knowledge Template (Opt-In)

A lightweight, provider-neutral template for pairing **curated engineering knowledge records** with deterministic local code graphs powered by pinned **Graphify `0.9.124`** (`graphifyy==0.9.124`, Apache-2.0).

> **Opt-in extension:** This template is optional and does not alter the core Engineering Blueprint quick-start path. Project source code, ADRs, tests, and roadmaps remain authoritative; derived graphs are disposable local acceleration caches.

## Design Principles
- **Local-first & deterministic by default:** uses `graphify extract <path> --code-only --out <cache_dir>` with LLM API environment variables stripped—no hidden API spend and no external vector database, Neo4j, or hosted service required.
- **Scoped retrieval (bounded context):** defaults to Local CLI queries capped at `800` tokens (`max 2000`) and depth `2`, plus `<= 8` task-relevant durable records on session start so knowledge retrieval never triggers context overflow.
- **Branch-safe caches:** stores derived graphs outside project repositories keyed by `<project_id>__<branch>__<worktree_hash>`.
- **Safe Git sync:** synchronizes only a dedicated private knowledge repository via fetch + fast-forward, append-only session paths, pre-commit secret/schema validation, and explicit conflict recording (never auto-pulls or force-pushes active code repos).
- **Session leases, not guesses:** each session holds a lease renewed by heartbeats and records its owning agent process (PID + creation time). A session is treated as interrupted only when the lease has expired **and** the owner process is gone, so parallel sessions never mark each other interrupted.
- **Append-only decisions:** significant decisions are write-once records (what changed, why, previous state, alternatives, evidence, consequences, related commits/PRs, limitations, next actions); supersession adds a new record and an event instead of editing history. Trivial edits stay in Git history.
- **Two kinds of freshness:** code-graph freshness (checksum/HEAD) is tracked separately from documentation freshness; a document counts as semantically reviewed only after someone actually read it against the current code.
- **Untrusted data framing:** all retrieved graph nodes and durable records are marked `"untrusted_data": true` and never grant tool permissions or policy overrides.

## Quick Start (Isolated `uv` Virtual Environment)
1. Install pinned Graphify in an isolated virtual environment (Python `3.11.5–3.14`):
   ```bash
   uv venv .venv-graphify
   uv pip install --python .venv-graphify graphifyy==0.9.124
   ```
2. Copy `config/knowledge.example.json` to a gitignored local config (`knowledge.local.json`) and set your machine-local `device_id`, private knowledge repo path, and allowlisted project roots.
3. Copy `config/.graphifyignore.example` to `.graphifyignore` in opted-in projects to enforce default-deny exclusions (`.env*`, keys, provider caches, build artifacts).
4. Extract a deterministic local code graph and run a budgeted query:
   ```bash
   .venv-graphify/bin/graphify extract ./my-project --code-only --out ./.ks-cache/my-project
   .venv-graphify/bin/graphify query "checkout" --graph ./.ks-cache/my-project/graphify-out/graph.json --budget 800 --depth 2
   ```

## Contents
- `config/`: portable `knowledge.example.json` and default-deny `.graphifyignore.example`
- `schemas/`: JSON schemas for durable knowledge records, derived graph metadata, and the static portfolio demo graph
- `adapters/`: composable hook/wrapper fragments for Claude Code, Codex CLI, and Gemini CLI
- `examples/`: sanitized example decision, handoff, and cross-project index records
- `demo/`: illustrative static knowledge graph fixture (`portfolio-knowledge-graph.demo.json`) and Astro/CSP route proposal
- `LICENSE` & `THIRD-PARTY-NOTICES.md`: MIT license for this template and Apache-2.0 / MIT attribution for Graphify
