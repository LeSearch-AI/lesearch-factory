# LeSearch Factory Review And Roadmap: 2026-05-30

## Verdict

LeSearch is usable today as a local MVP spine: Docker boots, gateway health/status works, the WebUI is served, demo runs spawn real child processes, and SSE streams lifecycle/log events.

It is not yet publication-ready or OpenSpec-contract-complete. The current product should be described as a working first slice, not as the finished "runs, watches, gates, remembers, reaches from any device" system.

## Evidence

- OpenSpec: `openspec validate bootstrap-lesearch-factory --strict` passed.
- Tests: `bun test` passed with 85 tests.
- Typecheck: `bun run typecheck` passed.
- Docker smoke: `just smoke` passed and preserved the pre-existing stack.
- Docker build: `docker compose build gateway` passed with `bun install --frozen-lockfile`.
- Live stack: `GET http://localhost:7700/health` returned `ok`; `GET /status` returned overall `ok` with gateway/postgres ok and tunnel not configured.
- Run lifecycle: `POST /runs` accepted demo agents; `GET /runs` showed the run succeeded; `/events` emitted run/session/log/succeeded events.
- WebUI: HTML served at `http://localhost:7700/`; `http://localhost:7777/` is intentionally not the active URL after cleanup.
- Visual check: desktop and 390px mobile headless Chrome screenshots were captured under `.omx/artifacts/`; mobile no longer clips `not_configured`.

## What Was Fixed During Review

- Aligned README, `just up`, and CLI `up` to the real WebUI URL: `http://localhost:7700`.
- Changed `doctor` to check compose host ports `7700` and `55432`, not stale `7777` or default Postgres `5432`.
- Added a regression test that locks the corrected `doctor` port behavior.
- Fixed root TypeScript tooling and project graph so `bun run typecheck` is a real gate.
- Tightened the Ollama fetch abstraction so tests typecheck without pretending stubs are full Bun `fetch`.
- Made `scripts/smoke.sh` leave a pre-existing compose stack running.
- Made the gateway Dockerfile copy all workspace manifests and require `bun install --frozen-lockfile`.
- Improved WebUI operator truth: load existing runs from `/runs`, render log message text for future events, escape dynamic agent output, add mobile wrapping, and add basic `aria-live`/focus treatment.

## Subagent Lanes

- Architecture/OpenSpec: implementation partially matches the MVP spine but not the full product contract.
- Docker/container verification: core stack works; smoke and typecheck had issues that were fixed here.
- UX review: WebUI is coherent but still too status-page-like; the review pass fixed run hydration, log message rendering, mobile wrapping, and basic live regions.
- CLI/TUI review: there is no terminal-native TUI; current surface is a plain CLI plus WebUI.
- Test/quality review: unit coverage is decent, but release-critical areas need more tests; typecheck was broken and is now green.
- Publishing/package review: not ready for npm, GHCR, Homebrew, GitHub Releases, or curl install as a versioned artifact.

## Highest-Priority Product Gaps

1. Add explicit component status for inference, memory migrations, WebUI/static assets, and agent registry readiness.
2. Persist run/session state and agent registry in Postgres instead of only in memory.
3. Add a real approval workflow: request event, WebUI approval card, allow/deny endpoint, audit event.
4. Wire memory migrations into compose boot; today `db/init` only enables `vector`.
5. Decide telemetry policy before public release: opt-in wording and sensitive property-key filtering must match the OpenSpec privacy promise.
6. Add a first-class run composer and agent roster so the first viewport feels like a multi-agent product, not only a status page.
7. Add command-specific CLI help and clarify that follow-mode logs intentionally stay open.
8. Add WebUI regression tests or a small screenshot smoke so the browser surface stays covered.

## Publication Plan

Start with truthful pre-release packaging:

1. Cut `v0.1.0-alpha.1` only after test, typecheck, smoke, Docker build, and install/uninstall smoke all pass from a clean checkout.
2. Use GHCR first for runtime images: `ghcr.io/lesearch-ai/lesearch-gateway` or a single `ghcr.io/lesearch-ai/lesearch`.
3. Publish npm libraries only when package metadata, `files` allowlists, version replacement for `workspace:*`, and tarball dry-runs are clean.
4. Keep `@lesearch/cli` out of npm as the primary installer until it installs pinned release assets instead of assuming a monorepo checkout.
5. Back `https://lesearch.ai/install` with a signed version manifest and pinned GitHub release artifact, not `main`.
6. Add Homebrew after a stable GitHub release tarball and SHA256 exist.

## Next Build Slice

The next product slice should be control-plane truth and real operator workflows:

- Status inventory expansion for inference and memory.
- Persistent run/session storage in Postgres.
- Real agent registry with readiness checks.
- Approval request and decision workflow.
- README "current vs next" section so public visitors understand exactly what works today.

That slice moves the product from demo orchestration toward a durable mission-control surface without trying to solve packaging and registries at the same time.
