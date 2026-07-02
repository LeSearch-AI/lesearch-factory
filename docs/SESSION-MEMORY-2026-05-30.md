# Session Memory: LeSearch Factory First Review

## Resume Anchors

- Current repo: `/Users/aryateja/Projects/lesearch`
- OpenSpec change: `openspec/changes/bootstrap-lesearch-factory`
- Prior Claude session resume command from user: `claude --resume 14652c29-5fc9-48ed-861c-bee2bdae8b98`
- User goal: review Docker/WebUI/TUI usability, document credits/resources, and plan how to expand and publish LeSearch in public package/registry surfaces.

## Product Context

LeSearch is positioned as "Less Search, More Agents": a lightweight local software factory for running multiple coding agents, watching them in a mission-control UI, gating actions, and remembering what they learn. The OpenSpec change scopes a TypeScript-first monorepo with `proto`, `core`, `gateway`, `webui`, `cli`, `inference`, `memory`, and `telemetry` packages.

## Handoff Claims To Re-verify

- Public repo `github.com/LeSearch-AI/lesearch-factory` exists and has 6 pushed commits.
- Docker compose boots gateway + Postgres and WebUI locally.
- `POST /runs` spawns real child processes and streams SSE to WebUI.
- CLI commands `up`, `down`, `status`, `logs`, `doctor`, and `uninstall` work.
- 88 tests were green across 8 packages.
- Remaining gaps: real agent CLI credential wiring, llama.cpp adapter, cloudflared/ssh/vnc end-to-end, signed install chain, enterprise k8s, nl2shell integration.

## Local Evidence Captured So Far

- `openspec --help` works and lists commands including `list`, `validate`, `show`, `status`, and `instructions`.
- `openspec list --json` reports `bootstrap-lesearch-factory` in progress with 33/47 tasks complete.
- `openspec validate bootstrap-lesearch-factory --strict` passes.
- Root README, package manifests, Docker compose, and OpenSpec artifacts are present.
- Six native subagents reviewed architecture, Docker, UX, tests, CLI/TUI, and publishing. Two additional lanes were rejected by the thread limit.
- Fresh local checks after cleanup: `bun test` passes 85 tests, `bun run typecheck` passes, `just smoke` passes, `docker compose build gateway` passes with frozen lockfile.
- Live product evidence: stack runs at `http://localhost:7700`; `/health` and `/status` are ok; `POST /runs` spawns demo child processes and `/events` streams logs/session events.
- WebUI cleanup landed: `/runs` hydration on load/reconnect, future log message rendering, dynamic HTML escaping, mobile wrapping, and basic live-region/focus treatment. Desktop/mobile screenshots were captured under `.omx/artifacts/`.

## Agent Lanes For Review

- Architecture/OpenSpec: MVP spine works, full product contract still incomplete.
- Docker/install: local stack usable; smoke behavior and frozen Docker install were fixed.
- WebUI UX: coherent but still needs stronger run composer/agent roster; run hydration, log message rendering, mobile wrapping, and basic accessibility treatment were fixed.
- CLI/TUI: no true TUI exists; current surface is CLI plus WebUI.
- Test/typecheck: tests green; typecheck was broken and is now green.
- Publishing: not ready; package metadata, versioning, signed artifacts, GHCR, npm, Homebrew, and install endpoint still need release work.
- Credits/resources: repo-local `credits/` registry created; financial numbers are user-provided until refreshed.

## Near-Term Product Direction

First improve trust surfaces: make local boot and status boringly reliable, align docs with actual ports, expose the first meaningful agent run in the UI, and define release targets before publishing. Then wire real agent CLIs, package the CLI, publish Docker images, and document versioning/release policy.

Recommended next slice: control-plane truth and real operator workflows. Expand `/status`, persist runs/agents in Postgres, implement approval request/decision flow, add agent registry readiness, and add README current-vs-next wording.
