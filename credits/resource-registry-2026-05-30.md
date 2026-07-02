# Resource Registry Snapshot: 2026-05-30

## Status Legend

- `verified`: checked directly in this repo/session.
- `user-provided`: supplied in session handoff, not refreshed yet.
- `pending-refresh`: known resource class, needs a current check.

## Data And Research Credits

| Resource | Status | Current Note | Refresh / Evidence |
| --- | --- | --- | --- |
| Bright Data accounts | user-provided | 4 accounts reported at $251.98 each, $1007.92 total. | Refresh with repo Bright Data CLI budget polling before paid use. |
| Overall registered credits | user-provided | $2340.14 remaining of $2387.91; $55.77 spent. | Refresh registry before EOD summary. |
| Bright Data MCP | verified | User handoff says no dedicated Bright Data MCP registered; current path is repo CLI/research engine. | Recheck with `codex mcp list` if connector behavior matters. |

## Compute Credits

| Resource | Status | Current Note | Refresh / Evidence |
| --- | --- | --- | --- |
| AMD GPU credit | user-provided | $87.91 manual registry entry, expiring 2026-06-06. | Verify account portal before queueing GPU work. |
| Local Docker Desktop / Docker Engine | pending-refresh | Needed for `docker compose up` and package smoke. | `docker info`, `docker compose ps`, `just smoke`. |
| Local CPU inference | pending-refresh | OpenSpec targets CPU-first GGUF via ollama/llama.cpp; llama.cpp is still P2. | Check `packages/inference` tests and host ollama state. |

## Distribution And Registry Surfaces

| Resource | Status | Current Note | Refresh / Evidence |
| --- | --- | --- | --- |
| GitHub repository | user-provided | `github.com/LeSearch-AI/lesearch-factory` reported public and pushed. | Verify remote with `git remote -v` and GitHub state before release work. |
| npm package registry | pending-refresh | Root package is currently private; publication readiness needs package scope/name/version decisions. | Inspect package manifests and npm auth when ready. |
| Docker image registry | pending-refresh | Compose builds local images; no registry publication verified yet. | Decide GHCR/Docker Hub target and add release workflow. |
| Homebrew/tap | pending-refresh | Useful for CLI install after first release; not verified. | Decide tap owner/name after signed release artifact exists. |
| curl install endpoint | pending-refresh | README advertises `https://lesearch.ai/install`; endpoint ownership/deploy state not verified. | Verify DNS/app hosting before public docs claim. |

## Verified Local Build Resources

| Resource | Status | Evidence |
| --- | --- | --- |
| Docker compose core stack | verified | `just smoke` passed on 2026-05-30; gateway/postgres stayed running because the stack pre-existed. |
| Gateway/WebUI local URL | verified | `GET http://localhost:7700/health` and `/status` returned ok; WebUI HTML is served from `/` on the same port. |
| TypeScript toolchain | verified | `bun run typecheck` passes after adding `typescript` and `bun-types` dev dependencies. |
| Bun test suite | verified | `bun test` passes 85 tests. |
| Gateway Docker build | verified | `docker compose build gateway` passes with `bun install --frozen-lockfile`. |

## Spend Guardrails

- Do not run paid `/search` calls during review.
- Do not start GPU jobs during review.
- Treat all handoff balances as stale until refreshed.
- Record every paid action with date, purpose, expected cap, actual spend, and output artifact.
