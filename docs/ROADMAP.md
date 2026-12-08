# Roadmap

Milestones, not task lists. Detailed acceptance criteria are written at each milestone's design gate.
**No time estimates until M1 has given us a measured pace.** Pace is reviewed weekly (~30 h/week).

Status vocabulary: Planned → Designed → Implemented → Tested → Evaluated → Reviewed → Approved → Integrated → Deployed.

## Core path

| | Milestone | Demo | Engineering core | Interview topics | Status |
|---|---|---|---|---|---|
| **M0** | Foundations | A repo with CI; one command brings up the dev environment | pnpm monorepo, CI gates, Docker Compose, context layers, skill vetting, **HLS discontinuity spike** | CI/CD, supply chain, AI-assisted development | **Done** 2026-12-08 (`v0.0`) |
| **M1** | First Broadcast | A script you approved airs exactly on time, after filler, in the browser | Episode state machine, Temporal (signals, timers, idempotency), playlist as a pure function, OIDC + sessions, cost ledger, first eval | Durable execution, idempotency, sessions vs JWT, HLS, crash recovery | Planned |
| **M2** | On Air | A real station at a public URL, playable on a phone | Terraform, ECS (playout as a single instance), RDS, S3 + CloudFront, Temporal Cloud, CD via OIDC, secrets | Zero-downtime deploys, IaC, least privilege, CDN caching, cost traps | Planned |
| **M3** | Listener Q&A | Listeners submit questions; the hosts discuss them on air | Listener auth + allowlist, batch moderation, duplicate grouping (first embeddings), 5+2 selection, freeze point, kill switch, SSE | Backpressure, rate limiting, prompt injection, deadline pipelines, durable log + notify, moderation evals | Planned |
| **M4** | Live Hosts | The hosts improvise, reacting to each other and to incoming questions | Performer workflow, lookahead, latency budgets, a "no new facts" gate | Real-time orchestration, latency budgets, graceful degradation, live-content evals | Planned |
| **M5** | Knowledge | Deeper research from more sources | Real RAG: ingestion, chunking, embeddings, HNSW, hybrid + RRF, reranking, source versioning and deletion | Chunking, hybrid retrieval, retrieval evals, reindexing, freshness | Planned |
| **M6** | Editorial Autonomy | The station plans its own week; trusted shows run without per-episode approval | Planner agent (raw vs LangGraph, judged on evals), topic memory, listener-driven topics, trust ramp, judge calibration | Agent vs workflow, agent evals, memory, controlled adaptation | Planned |
| **M7** | Reliability & Scale | Survives injected failures on air; measured capacity numbers | Failure injection, local TTS fallback, circuit breakers, adaptive bitrate, k6, SLOs + error budgets, runbooks, backup-restore drill | SLOs, capacity planning with data, disaster recovery, incident investigation | Planned |

**Ordering principles**
- Reliability is not deferred. Every milestone ships its own failure scenarios; M7 consolidates and measures at scale.
- M4 (live) comes before M5 (RAG): ad-libs can't add facts, so they don't depend on RAG.
- M3's Q&A retrieval (full-text search over the episode's sources) becomes the **baseline** that M5 must beat.

## Experiments (optional, off the core path)

| Experiment | What it teaches | Earliest |
|---|---|---|
| Our RAG vs LlamaIndex on the same evals | Framework vs custom, measured | after M5 |
| A local LLM for moderation | Eval-driven model routing, self-hosted inference | after M3 |
| Kubernetes (kind locally, a brief EKS run) | Orchestration compared with ECS | after M2 |
| Redis | Only on a measured need | when needed |
| React Native client | API backward compatibility in practice | after M3 |
| Live voice participants (WebRTC / LiveKit) | Fully live conversation (Part 6) | after M4 |

## M0 — Foundations (detail)

1. **Documentation** (this set): product, architecture, ADRs, roadmap, working agreements, learning tracking, root `CLAUDE.md`. *Integrated (PR #1).*
2. ~~Open decision: learning docs in the public repo?~~ **Decided:** `LEARNING.md` and `INTERVIEW_PREP.md` are local-only (gitignored). MIT license.
3. Create the public GitHub repo, protect `main` and add the PR template. *Integrated 2026-11-23.*
4. Toolchain: pnpm workspace, TypeScript strict, ESLint, Prettier, Jest, husky + lint-staged, gitleaks, plus a walking skeleton (api `/health`, a trivial worker workflow, a playout loop with the leader lock, a web page). *Integrated (PRs #2–#4).* The module-boundary lint rule moves to M1, when there is more than one module to separate.
5. Docker Compose: Postgres 17 + pgvector, RustFS (S3; replaces MinIO, see the ADR 0018 amendment), Temporal dev server, otel-lgtm. *Integrated (PR #5).*
6. CI workflow with the required checks: frozen install, format, lint, typecheck, tests, build, gitleaks, dependency audit. Migration, OpenAPI-diff, eval and E2E checks join as their subjects appear (M1). *Integrated (PR #6).*
7. Context layers: `.claude/rules/` (path-scoped) and project skills (`pr-prep`, `learning-checkpoint`). Vet and vendor the third-party skills (Vercel React, security-guidance). *Tier 3 per skill.* Own rules and skills: *Integrated (PR #7, #8).* Third-party: *Integrated (PR #9, ADR 0021)*: Vercel React best practices vendored; composition patterns not adopted; security-guidance replaced by ESLint rules, revisit at M1.
8. **Spike — HLS discontinuities:** about 10 Kokoro-voiced clips joined with `EXT-X-DISCONTINUITY`, played on hls.js, iOS and Android. Decides between ADR 0005's design and the B1 fallback. *Needs a TTS provider key (external cost: cents).* *Done 2026-11-25: ADR 0005 validated with constraints (speech boundaries inaudible on hls.js and Safari). Used local `say` audio instead of a TTS key; the key moves to M1.*
9. **Invariant-reviewer subagent:** a read-only Claude Code subagent (`.claude/agents/invariant-reviewer.md`) that reviews a branch's diff against the `CLAUDE.md` invariants and ADRs, run by `pr-prep`. Measured by its own eval set ([baseline](../evals/baselines/invariant-reviewer.json)). *Integrated (PR #11).*

**M0 close-out (2026-12-08)**
- **Demo, run for real on `main` (049859f):** `pnpm check` green (web 9 tests, server 9), `pnpm build` green.
  `pnpm dev:infra` brought up Postgres, RustFS, Temporal and otel-lgtm healthy; api, worker, two
  playout instances and web started. `/health` returned 200 (database up), the page rendered "API and
  database are up", the skeleton workflow returned `pong: M0` through the Temporal CLI, and after
  `SIGKILL` on the playout leader the standby took over in 3.2 s (Postgres freed the advisory lock).
- **Golden path:** none yet; the golden-path E2E arrives with the first broadcast (M1). CI is green on `main`.
- **Cost report:** no paid API, TTS or cloud spend in M0. The spike used local macOS `say` audio, and
  the invariant-reviewer evals ran on the Claude subscription. Budget (ADR 0012) untouched; cost per
  episode starts with M1.
- **Learning checkpoint:** held 2026-12-08 (results in the local learning docs).
- **Context-layer audit** (`/claude-api prompt-audit`, 2026-12-08): instructions clean (every rule
  carries a reason or a policy). Fixed stale facts: planned rules, skills, nested `CLAUDE.md` and
  layout described as existing; a history note and a model-relative claim in `web.md`.

**Carried into M1 (known issues)**
- Playout leader lock → a lease with expiry and a fencing token. The session lock can't detect a hung
  leader, and a power or network loss is only noticed by TCP keepalive (default ~2 h on Linux).
- Graceful shutdown can hang on preconnected sockets. Fix before M2.
- Module-boundary lint rule (task 4).
- Revisit `security-guidance` (ADR 0021). The lint rules don't cover `require('child_process')`.
- `compose.yaml` hard-codes host ports, so `pnpm dev:infra` fails when another local project holds
  5432. Make the ports configurable, with `DATABASE_URL` in step.
- ESLint lints git-ignored files: leftover spike outputs (`spikes/*/out/`) on a `main` checkout fail `pnpm lint`.
- **Riskiest M1 assumption: voice quality.** Test Kokoro early, on a two-host script through the spike
  pipeline, before building the production path. If it fails, premium TTS breaks the ADR 0012 budget.
- A red-team eval set for listener text goes into the M3 brief.

**Needed from the engineer:** an Anthropic API key with a $40 spending cap, an OpenRouter or DeepInfra key, a Google OAuth client, a Langfuse Cloud account, approval to create the public repo.

## M1 — First Broadcast (scope)

**In scope**
- A seeded show with 2 presenters.
- A producer signs in (Google OIDC, sessions, roles) and creates an assignment.
- Research from Wikipedia only (sources stored with attribution) produces a structured script with citations, then `awaiting_approval`.
- The studio review page: script plus sources, approve or reject with a reason code.
- After approval: TTS line by line with hosted Kokoro, loudness normalization, HLS segments in S3 (RustFS locally), then `ready`.
- Playout with a filler library (station IDs, a disclosure segment, royalty-free music) and a hard start.
- The web player with "now playing" in sync with the audio.
- The cost ledger, a trace from assignment to published segment, Langfuse traces, and a faithfulness eval (~20 cases) plus deterministic checks.

**Acceptance scenarios**

| Scenario | Expected |
|---|---|
| Approve, then wait for the slot | The show starts on its slot after filler |
| Reject | No TTS spend |
| Approval deadline missed (short deadlines configured for the demo) | Filler or a rerun airs; the episode is marked `missed` |
| Worker killed during TTS | Resumes with no duplicate TTS spend |
| Playout killed | Another instance resumes. A glitch, not silence, within the buffer budget. |
| Studio endpoints | Pass the permissions matrix |

**Deferred:** the planner, RAG and embeddings, Q&A and listener auth, SSE, ad-libs, adaptive bitrate, the cloud, local TTS, load and fault-injection tooling, the LangGraph comparison, React Native.
