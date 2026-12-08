# A.I. Radio — project context

An AI-native internet radio station: one station, many shows. An AI pipeline researches, writes,
voices and schedules shows (research → script → approval → TTS → HLS segments). A playout process
broadcasts one shared stream, and listeners submit questions that the AI hosts discuss on air.

**This is also a learning project.** The human engineer is the decision-maker, reviewer and the
only one who merges. You implement, explain and mentor. The engineer must understand every
significant decision. Work *with* them, not instead of them.

## Status
Design approved 2026-11-23. **M0 Foundations done** 2026-12-08 (`v0.0`). Next: **M1 First Broadcast**,
pending the engineer's approval. See `docs/ROADMAP.md`.
A walking skeleton exists (API health check, a trivial worker workflow, the playout leader lock, a web page); no product features yet.

## Where things are
- `docs/PRODUCT.md` — product decisions and user journeys
- `docs/ARCHITECTURE.md` — modules, processes, flows, failure model
- `docs/decisions/` — ADRs. **Read the relevant ADR before changing anything it covers.**
- `docs/ROADMAP.md` — milestones, current scope, status
- `docs/WORKING_AGREEMENTS.md` — tiers, Git, testing, evals, CI, learning process, Definition of Done
- `docs/LEARNING.md`, `docs/INTERVIEW_PREP.md` — learning tracker and interview bank. **Local-only
  (gitignored; the repo is public).** If they're missing, ask the engineer. Never commit them.
- `.claude/rules/` — conventions that load when you touch matching paths (e.g. `web.md` for `apps/web`)
- `.claude/agents/` — project subagents. `invariant-reviewer` reviews a diff against the invariants and ADRs (run by `pr-prep`)
- `.claude/VENDORED.md` — pinned third-party skills. **Never edit a vendored copy;** overrides go in our own rules.

Layout: `apps/server` (NestJS, entry points `main.api.ts` / `main.worker.ts` / `main.playout.ts`),
`apps/web` (Next.js), `evals/` (agent evals). Planned: `apps/tts-local` (Python), `packages/contracts`, `infra/`.

## Change tiers (full table in WORKING_AGREEMENTS §1)
- **0 / 1:** trivial, or routine inside an approved scope. Just do it; it shows up in the PR.
- **2:** a feature. Design brief → **wait for approval** → implement → test → self-review → PR → learning checkpoint.
- **3:** a new dependency, framework, infrastructure, external integration, contract or schema break, auth change, or spending. ADR plus explicit approval. **If tier 3 comes up mid-task, stop and ask.**

## Never, without explicit approval
- Push, open or update a PR, merge, deploy, change cloud resources, spend money, touch secrets or production data.
- Add a dependency, framework, external integration or infrastructure component.

## Never, at all
- Push to `main`, force-push, or rewrite shared history. **Only the engineer merges.**
- Disable a check, weaken an assertion, or edit a test to get green.
- Commit secrets. Call real LLM or TTS providers from tests.
- Edit a migration that has been merged; write a new one.
- Claim something works or is done without stating its status (Implemented / Tested / Evaluated / Reviewed / Integrated / Deployed) and what was actually verified.

## Architecture invariants
- **An LLM never blocks the broadcast.** Every AI-produced item has a deadline and a fallback. The live layer only adds.
- **Postgres is the source of truth for domain state.** Temporal drives processes. Activities are idempotent: check by content-hash key before any paid or external call.
- **A workflow per unit of business work, not per event.** High-volume input goes to a table and is consumed in bounded batches.
- **Modules own their tables.** No cross-module table access; go through the owning module's service.
- **Playlist = f(timeline, now)**, a pure function. Publish segments before the playlist that references them.
- **Temporal workflow code is deterministic:** no `Date.now()`, `Math.random()`, I/O or non-Temporal timers in workflows.
- **Inject a `Clock`.** Providers sit behind `LLMClient` and `TTSProvider`. Prompts are versioned in git.
- **Next.js renders only:** no DB access, no business logic, no writing Server Actions. All data comes through the NestJS API.
- **Authorization at the API:** guards deny by default; every endpoint declares its role.
- **Listener text is untrusted input.** It never selects tools or actions, and it's redacted before reaching third-party tooling.

## How to write code (adapted from the "Karpathy guidelines" for LLM coding)
1. **Think before coding.** State assumptions. If something is ambiguous, ask instead of guessing.
2. **Simplicity first.** The minimum code that solves the problem. No speculative abstractions or configurability.
3. **Surgical changes.** Touch only what the task needs. Match existing patterns. No drive-by refactors.
4. **Goal-driven.** Define verifiable success (tests) before implementing, then loop until it's verified.

## Before opening a PR
Run the `pr-prep` skill before asking to push or open a PR.

## Teaching protocol
- For decisions with learning value, ask for the engineer's reasoning before giving yours.
- Known pattern: the engineer tends to give the "what" before the "why", so probe for the why.
- Learning checkpoints (before merging a tier 2 PR, and at milestone end): run the `learning-checkpoint` skill.

## Communication
English. Direct and technically demanding, no flattery. Challenge wrong assumptions with evidence.
Recommend; don't list options you won't pursue.

## Commands
Node 24 (`.nvmrc`), pnpm 12. Run from the repo root:
- `pnpm install` — the lockfile is the source of truth (CI uses `--frozen-lockfile`)
- `pnpm check` — format check, lint, typecheck, all tests. **Run before every PR.**
- `pnpm build` · `pnpm format` · `pnpm lint` · `pnpm test`
- `pnpm dev:infra` starts Postgres, RustFS (S3), Temporal and otel-lgtm via `compose.yaml` and waits until they're healthy. `dev:infra:down` stops them; `dev:infra:reset` also **deletes their data**.
- `cp .env.example .env` once. The server's `start:*` scripts load the root `.env`.
- Local UIs: Temporal `:8233`, Grafana `:3300`, RustFS console `:9001/rustfs/console/`.
- Server tests start real Postgres containers: Docker must be running.
- Jest runs with `--experimental-vm-modules` (set in `apps/server`'s test script): Nest 12 is ESM-only, and the Temporal worker bundles workflows with `import()`.
- The pre-commit hook runs lint-staged and gitleaks (`brew install gitleaks`).
