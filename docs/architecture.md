# VoxFlow Lead Engine — Architecture (v1)

| Field                  | Value                                                       |
| ---------------------- | ----------------------------------------------------------- |
| Status                 | Approved for build                                          |
| Version                | 1.0 (matches PRD v0.2)                                      |
| Date                   | 3 Nov 2026                                                  |
| Owner                  | Muhammad Fahad                                              |
| Source of requirements | [`docs/prd.md`](./prd.md) — every FR/NFR below refers to it |
| Decisions              | [`docs/adr/`](./adr/) — each major choice has an ADR        |

This document says **how** v1 is built. The PRD says **what** and **why**. If the two disagree, stop and fix one of them through the change process in [`CONTRIBUTING.md`](../CONTRIBUTING.md) before writing code.

## What is on `main` (28 Nov 2026)

This document describes the whole v1 design. Only part of it is built; the rest is roadmap and is marked where it appears.

| Part                                                                              | State                                             |
| --------------------------------------------------------------------------------- | ------------------------------------------------- |
| Campaign stage (§5.1), lead graph enrich → score → solution (§5.2)                | Built: the solution agent (#19) is the only agent |
| Dashboard: campaigns, lead table with CSV export, lead page                       | Built (#16, #24)                                  |
| Ports: lead source, web reader, web context, LLM, embedding (§8)                  | Built, each with a real and a fake adapter        |
| Worker loops `campaign-runner`, `lead-runner` (§9)                                | Built; a finished campaign stays at `SCORING`     |
| `GET /ready` (§13)                                                                | Built with the database check only                |
| Script agent (§5.2, §6)                                                           | Roadmap, #20 (`v0.3.0` milestone)                 |
| Campaign approval with durable suspend (§5.3)                                     | Roadmap, #23 (`v0.3.0` milestone)                 |
| Settings page, Gatekeeper policies, calls, webhooks, reconciliation (§7, §9, §10) | Roadmap, #25–#29                                  |
| Booking, tunnel, backups, retention, funnel and costs pages, alerts               | Roadmap, #33–#38                                  |
| Run timeline (FR-35), eval set in CI (`evals/`)                                   | Roadmap, #30, #21                                 |

---

## 1. System context

```mermaid
flowchart LR
  F[Founder<br/>browser on laptop] -->|localhost:3000| WEB[Dashboard<br/>Next.js]
  WEB -->|localhost:4000 REST| API[API process<br/>HazelJS]
  WRK[Worker process<br/>HazelJS] --> DB[(PostgreSQL 17<br/>+ pgvector)]
  API --> DB
  WRK --> APIFY[Apify<br/>Google Maps actor]
  WRK --> SITES[Clinic websites]
  WRK --> LP[Lightpanda<br/>Docker]
  WRK --> PPLX[Perplexity<br/>Search + Embeddings]
  WRK --> LLM[Anthropic<br/>Claude Haiku 5.5]
  WRK --> VAPI[Vapi]
  API --> GCAL[Google Calendar]
  VAPI -->|phone call, Urdu| BIZ[Business]
  VAPI -->|webhooks + tool calls| CF[Cloudflare Tunnel<br/>hooks.voxflow.agency]
  CF -->|3 allowed paths only| API
```

Everything except the outside services runs on the founder's Windows laptop (ADR-0003). Vapi, Google Calendar and the Cloudflare Tunnel are roadmap; nothing connects to them yet.

## 2. Containers and processes

| Unit                                      | Runs as                                    | Port                     | Job                                                                                         |
| ----------------------------------------- | ------------------------------------------ | ------------------------ | ------------------------------------------------------------------------------------------- |
| `apps/web`                                | `pnpm --filter web dev` (Next.js)          | 3000, localhost only     | Dashboard pages (FR-30, FR-31)                                                              |
| `apps/api` — API entry `src/main.ts`      | `pnpm --filter api dev`                    | 4000, bound to 127.0.0.1 | REST for the dashboard; roadmap: Vapi webhook + tool routes, approvals, calendar slot cache |
| `apps/api` — worker entry `src/worker.ts` | `pnpm --filter api worker`                 | none                     | Pipeline runs; roadmap: call dispatcher, reconciliation, retention, backups                 |
| `postgres`                                | Docker, image `pgvector/pgvector:pg17`     | 5432                     | All data, vectors, HazelJS durable runs                                                     |
| `lightpanda`                              | Docker, image `lightpanda/browser:nightly` | 9222 (CDP)               | Renders JavaScript-only websites (ADR-0004)                                                 |
| `cloudflared`                             | Windows service (Cycle 4)                  | —                        | Public HTTPS for 3 paths only (ADR-0003)                                                    |

There is **no Redis and no message broker** in v1 (ADR-0002). Database state is the queue: the worker polls for due work.

**Why two processes from one codebase.** The API must answer Vapi's in-call tool requests in under 2 seconds (NFR-3); long pipeline work must never block it. Both share modules, adapters and the Prisma client.

## 3. Repository layout

```
voxflow-lead-engine/
├── apps/
│   ├── api/                       # HazelJS — API + worker
│   │   └── src/
│   │       ├── main.ts            # API entry
│   │       ├── worker.ts          # Worker entry
│   │       ├── config/            # env schema (Zod), loaded once at startup
│   │       ├── modules/           # one HazelJS module per area
│   │       │   ├── campaigns/     # controller + service + repository
│   │       │   ├── leads/
│   │       │   ├── catalog/
│   │       │   ├── approvals/
│   │       │   ├── calls/
│   │       │   ├── booking/       # slot cache, getSlots, bookSlot
│   │       │   ├── webhooks/      # /webhooks/vapi
│   │       │   ├── settings/
│   │       │   ├── costs/
│   │       │   └── health/
│   │       ├── pipeline/          # AgentGraph definitions + function-node steps
│   │       │   ├── discover.step.ts
│   │       │   ├── enrich.step.ts
│   │       │   ├── score.step.ts
│   │       │   └── lead.graph.ts
│   │       ├── scoring/           # PURE functions: signals → points → tier
│   │       ├── agents/            # @Agent classes (see §6)
│   │       ├── policies/          # Gatekeeper / PolicyEngine rules
│   │       ├── scheduler/         # worker loops (§9)
│   │       ├── adapters/          # ports + real + fake (§8)
│   │       └── db/                # Prisma client, transaction helper
│   └── web/                       # Next.js App Router dashboard
├── packages/
│   └── shared/                    # Zod schemas + inferred types used by api AND web
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── config/
│   ├── niches/dental-clinic.json  # seed niche profile (weights, filters, script template)
│   └── catalog/services.json      # seed service catalog (draft until Q5)
├── fixtures/                      # fictional demo data only (NFR-6)
├── evals/                         # golden set of 10 fictional clinics (NFR-9)
├── docs/                          # prd, architecture, adr, standards, retros
├── docker-compose.yml
├── prisma.config.ts
└── .env.example
```

Not in the tree yet (roadmap): the `approvals/`, `calls/`, `booking/`, `webhooks/`, `settings/` and `health/` modules, `policies/` and `evals/`. `/ready` is registered in `src/server.ts` instead of a `health/` module.

Rules: a module never imports another module's repository; it calls that module's service. Adapters are only reached through their port interface. `scoring/` imports nothing that does I/O.

## 4. End-to-end flow

```mermaid
sequenceDiagram
  autonumber
  participant W as Dashboard
  participant A as API
  participant K as Worker
  participant D as Postgres
  participant V as Vapi
  W->>A: POST /campaigns {nicheSlug, city, areas}
  A->>D: Campaign(status DISCOVERING)
  K->>D: poll: campaign DISCOVERING
  K->>K: discover step (Apify via port) → Leads
  loop per lead (own AgentGraph run)
    K->>K: enrich → score → [cold? stop] → solution agent → script agent
  end
  K->>D: campaign AWAITING_APPROVAL; approval agent suspends (durable)
  W->>A: POST /campaigns/:id/approve
  A->>K: approveAndResume → CallAttempt rows (SCHEDULED)
  K->>K: dispatcher: Gatekeeper policies → caller agent → placeCall
  K->>V: create call (idempotency key)
  V->>A: tool call getSlots / bookSlot (during call)
  V->>A: end-of-call webhook
  A->>D: store transcript; outcome agent → result, reason, remarks
```

Built today: steps 1–5, except the script agent at the end of step 5. Approval (step 6) and everything after it are roadmap.

## 5. Pipeline design

### 5.1 Campaign stage (function code, no LLM)

1. **Grid** (FR-2): `searchTerms × areas` from the niche profile and campaign. Each search capped at `maxResultsPerSearch` (default 100). If the chosen Apify actor supports a city-wide or polygon search with equal coverage, the grid collapses to one search per term — decided in Cycle 1 and recorded in ADR-0010.
2. **Discover** (FR-5–FR-8, ADR-0015 pass 1): run Compass per search with the area's polygon from `config/areas/`, validate each item with `CompassPlaceItem` (an invalid item is logged by place ID and skipped), normalize phone to E.164 `+92…` and URL, insert by `(organizationId, placeId)`. A row that already exists increments the campaign's `duplicateCount` and is not re-processed. The one exception is a place filtered out as temporarily closed that a later search shows open: it moves to the campaign that saw it open and is filtered again. After the last search, the ideal-client filter sets `status = FILTERED_OUT` + `filterReason`, because chains need the whole campaign's names.
   - **Paying once:** each search's `CostRecord` is written before `LeadSourcePort.start`, holding the run's charge limit until `collect` gives the true charge; the run ID is added right after the start. A stored search is skipped; one with a run ID is collected again. A record with no run ID means a run may exist, so the campaign pauses and never starts one by itself. The reason sends the founder to the Apify console, and resuming means "I checked": that record is marked abandoned, keeps its reserved amount on the day's total, and a new run starts under a new reservation. Resuming without checking can pay for one extra run, capped by its limit and counted.
   - **Stopping:** before each start the runner renews its lease on `Campaign.discoveryClaimedAt`. One transaction under a `pg_advisory_xact_lock` per organization then checks the claim and the cap and writes the reservation, so two runners cannot both fit. The lock ends before the Apify request. If the day's Apify spend (Asia/Karachi day) plus the run's charge limit would pass the cap, the campaign pauses with a `pauseReason`. A failed start keeps its reservation. An area with no polygon pauses it before any charge. A run that failed, timed out or found no valid places keeps what it returned and pauses the campaign; nothing re-runs by itself, and resuming moves on to the next search. A run collected after its record was abandoned, or after the campaign left `DISCOVERING`, stores nothing and its run ID goes to the log. If an operator paused the campaign, a failed run's reason is written on that pause, and resuming reads the run again without paying. An unexpected error pauses it with a fixed reason. On a shutdown signal the worker refuses to begin a new reservation and start, and waits a bounded time for a start to save its run ID; a start whose reservation was already under way still goes out.

### 5.2 Lead stage — one `AgentGraph` run per lead

```
enrich (function) → score (function + LLM labelling) → route
  route: tier COLD → END
         tier WARM/HOT → solution (agent) → script (agent) → END
```

Built: enrich, score and the solution agent. The script agent is roadmap (#20), so today a WARM or HOT lead's run ends after the solution.

One graph run per lead means one lead's failure never touches another (FR-32, NFR-1). The run ID is stored on the lead; the run timeline (FR-35) is read from HazelJS's timeline store.

**Enrich** (FR-9–FR-12): `WebReaderPort.read(url)` tries plain fetch (Cheerio parse); if visible text is under a threshold (default 200 characters) it retries through Lightpanda; on 403, challenge page or error it marks `websiteStatus = UNREADABLE`. Reads homepage + one contact page, respects robots.txt for each origin it reaches (RFC 9309: a missing file allows everything, a 5xx disallows everything), one in-flight request per domain, 3 retries on network errors only. The enrich step stores `websiteStatus`, emails, `wa.me` and `api.whatsapp.com` links, social profile links, the booking and chat flags (null when unreadable) and the first doctor named as `decisionMakerName`. Perplexity context runs only for leads that passed the filter.

**Website address check** (ADR-0003): the plain GET connects only to public unicast addresses; Lightpanda renders are checked but not pinned (accepted risk, ADR-0004, #94). Robots.txt, homepage, contact page and every redirect hop go through a DNS lookup that refuses the name when any of its addresses is private, loopback, link-local, CGNAT, multicast, reserved or IPv4-mapped; Node connects to the address that lookup returned, so the check cannot be rebound. IP literals and non-http(s) URLs are refused before connecting. Lightpanda loads only the URL the checked fetch ended on. Every request it makes over CDP (redirects, scripts, XHR) is intercepted and its address checked when requested, not pinned; the URL a render ends on is checked again, and a refused one makes the site `UNREADABLE`. Not covered: Lightpanda resolves the name again itself inside Docker after our check, so DNS rebinding against a render can still reach a private address. On Docker Desktop that includes `host.docker.internal`, which reaches the laptop's 127.0.0.1 services such as the API (:4000) and the dashboard (:3000), and Lightpanda's own CDP port on the container's loopback. The interception has been shown only against a stand-in browser in the tests and in one local manual check on real Lightpanda; the `pnpm read-website` instructions say how to repeat that check.

**Score** (FR-13–FR-15): the LLM (via `LlmService`, task `REVIEW_LABELLING`, one call per lead) labels the unlabelled reviews among the 30 newest; the answer is validated by Zod against the ids sent and the niche's `reviewLabels`, and star-only reviews get `OTHER` without a call. Demo mode replays the answers `pnpm llm:record` saved; a prompt change needs a new recording. Plain code in `scoring/` turns labels + enrichment facts into `Signal` rows using the niche profile's weights. Score = sum of signal points. Tier thresholds: hot ≥ 70, warm 45–69, cold < 45.

### 5.3 Campaign approval (FR-19) — roadmap, #23

Not built. `approveAndResume` in `@hazeljs/agent` 2.1.3 runs the approved tool again when it is called a second time on the same run (README → Contributions to HazelJS), so #23 needs its own guard.

When every lead in a campaign has finished its lead graph, the worker sets `AWAITING_APPROVAL` and runs the **approval agent**, whose single tool `queueCampaignCalls` has `requiresApproval: true`. With `durableSuspend` and the SQL run store, the pending approval lives in Postgres and survives restarts (NFR-2). The dashboard's approve/reject calls `AgentOS.approve` / `reject`. On approve, the tool creates attempt-1 `CallAttempt` rows for every `READY_TO_CALL` lead, scheduled across the next calling windows.

## 6. Agents

| Agent            | Model task key     | Tools                                   | Output (Zod in `packages/shared`)                                                                                                                                                | FR           |
| ---------------- | ------------------ | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `solution-agent` | `SOLUTION`         | `searchCatalog` (pgvector top-5)        | `{ serviceSlug, reason, signalIds[] }` — serviceSlug must be in the catalog, every signalId must belong to the lead; else retry once, then `NEEDS_REVIEW`; or `NO_STRONG_SIGNAL` | FR-16, FR-17 |
| `script-agent`   | `SCRIPT`           | none                                    | `{ problemLine, solutionLine, variables }` — only fills template variables; never rewrites the template                                                                          | FR-18        |
| `approval-agent` | none (no LLM step) | `queueCampaignCalls` (requiresApproval) | —                                                                                                                                                                                | FR-19        |
| `caller-agent`   | none               | `placeCall` (Gatekeeper-checked)        | —                                                                                                                                                                                | FR-21–FR-23  |
| `outcome-agent`  | `OUTCOME`          | none                                    | `{ result, reasonCode?, remarks, callbackAt?, decisionMakerName? }`                                                                                                              | FR-28, FR-29 |

Only the solution agent is built (#19; registered in the runtime as `solution`); the script, approval, caller and outcome agents are roadmap (#20, #23, #27, #28).

The model for each task key comes from `Settings.llmModels` (default `claude-haiku-5-5` for all; Cycle 2 compares against `gpt-6-luna` for `SCRIPT`, ADR-0006). All LLM calls go through `LlmService` (`apps/api/src/llm/`), the gate above `LlmPort`: it takes the model from Settings, refuses a call whose worst case could pass the monthly LLM cap (Asia/Karachi month), records a `CostRecord` for every attempt, and validates the answer with the task's Zod schema, retrying once (FR-13, FR-33).

The live call's conversation model is configured in Vapi, not here, and is billed with the call.

## 7. Policies (Gatekeeper, default deny) — roadmap, #26

Checked before every `placeCall` (FR-21). Each denial is stored on the attempt as `deniedBy`.

| Policy id           | Rule                                                                              | Default                                                   |
| ------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `calling-hours`     | now (Asia/Karachi) inside an allowed window                                       | Mon–Sat 10:00–13:00, 15:00–18:00; Fri 12:30–15:00 blocked |
| `do-not-call`       | phone not in `DoNotCall`                                                          | —                                                         |
| `attempt-limit`     | fewer than 2 dialled attempts for this place ID **and** this phone, all campaigns | 2                                                         |
| `spend-cap`         | today's Vapi spend < daily cap; month's LLM spend < $10                           | from Settings                                             |
| `health`            | database, worker and tunnel all healthy                                           | —                                                         |
| `campaign-approved` | campaign status is `CALLING`                                                      | —                                                         |

**Agent tools outside the call path.** The solution agent's `searchCatalog` (#19) is read-only: it embeds the lead's own evidence and reads the active catalog; it takes no model input, contacts no business and writes only its own cost record. Its cost is held by the spend caps instead (the LLM gate for the agent's turns, the Perplexity daily cap for the query embedding). Gatekeeper does not wrap agent tools yet; when it does (default deny), `searchCatalog` needs an explicit allow rule.

## 8. Adapters (ports and adapters, ADR-0007)

| Port             | Real adapter                                                                 | Fake adapter (demo + tests)                                          | Used by                |
| ---------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------- |
| `LeadSourcePort` | Apify: Compass places (ADR-0015); reviews come in #12                        | `fixtures/places/*.json`                                             | discover               |
| `WebReaderPort`  | fetch + Cheerio, Lightpanda via `puppeteer-core` CDP                         | `fixtures/sites/*.html`                                              | enrich                 |
| `WebContextPort` | Perplexity Search API                                                        | `fixtures/context/*.json`                                            | enrich                 |
| `LlmPort`        | `@anthropic-ai/sdk` → Anthropic, thinking off, JSON schema output (ADR-0006) | recorded responses in `fixtures/llm/<task>/<hash>.json`              | agents, labelling      |
| `EmbeddingPort`  | Perplexity `pplx-embed-v1-0.6b` (1024 dims)                                  | deterministic hash vectors                                           | catalog, solution      |
| `VoicePort`      | Vapi REST (create call, get call)                                            | simulated call that posts a fixture webhook to the API after a delay | caller, reconciliation |
| `CalendarPort`   | Google Calendar API (free/busy, insert event with Meet)                      | in-memory calendar                                                   | booking                |

`VoicePort` and `CalendarPort` are roadmap (#27, #33); the other five ports are built. `DEMO_MODE=true` binds every port to its fake. Selection happens once, in the DI module, never with `if (demo)` inside business code.

## 9. Worker loops

| Loop              | Interval          | Does                                                                                               | FR / NFR    |
| ----------------- | ----------------- | -------------------------------------------------------------------------------------------------- | ----------- |
| `campaign-runner` | 10 s              | Advances campaigns: discover, start lead graphs, detect completion → approval                      | FR-3        |
| `lead-runner`     | 10 s              | Picks leads with pending steps (max N concurrent), resumes failed-then-retried leads               | FR-32       |
| `call-dispatcher` | 30 s              | Due `SCHEDULED` attempts → policies → `placeCall`                                                  | FR-20–FR-23 |
| `reconciliation`  | on start + 15 min | Attempts `DIALING` with no result after 20 min → `VoicePort.getCall` → same handler as the webhook | FR-28       |
| `retention`       | daily 03:00 PKT   | Clears transcript + recording URL older than `retentionDays` (default 90)                          | NFR-6       |
| `backup`          | daily 02:00 PKT   | `pg_dump` to `BACKUP_DIR` (a Google Drive–synced folder)                                           | NFR-12      |

Built: `campaign-runner` (without the completion → approval step) and `lead-runner`. The other four loops are roadmap (#27–#29, #36). Every loop is idempotent: running it twice does nothing extra (NFR-1). Locking uses `UPDATE … WHERE status = X RETURNING` claims so a restart never double-dials (NFR-2).

## 10. Calls, booking and webhooks — roadmap, #27, #28, #33

None of this section is built; no business has been called.

**Placing a call.** `VoicePort.createCall({ assistantId, phoneNumberId, customer: { number }, variableValues, metadata: { attemptId } })` with `idempotencyKey = attemptId`. Attempt moves `SCHEDULED → DIALING`.

**In-call tools** (Vapi server tools pointing at the tunnel):

| Path                         | Purpose              | Contract                                                                                                                                                                          |
| ---------------------------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /vapi/tools/get-slots` | 2 free slots         | Answers from the **in-memory slot cache** refreshed every 5 minutes from Google Calendar free/busy (ADR-0008). p95 < 2 s.                                                         |
| `POST /vapi/tools/book-slot` | Book the chosen slot | Live free/busy re-check, then insert event with Meet link; if taken, returns the next free slot. Creates `Meeting`. Idempotent on `attemptId + slotStart`.                        |
| `POST /webhooks/vapi`        | End-of-call report   | Verify shared secret → store transcript, recording URL, duration, cost → outcome agent → update lead (FR-28, FR-29). Respond 200 fast, process after. Idempotent on `vapiCallId`. |

Cloudflare Tunnel ingress allows exactly these three paths; every other path returns 404 (NFR-5). Exact Vapi payload and secret-header names are taken from Vapi's docs at implementation time and pinned in tests.

**Attempt rules** (FR-23): attempt 2 only after `NO_ANSWER`, `CALLBACK_REQUESTED` or `NOT_DECISION_MAKER`, scheduled in the opposite window on the next allowed day or at the requested time. `FAILED` retries up to 3 times without consuming an attempt.

## 11. Data model

Defined in [`prisma/schema.prisma`](../prisma/schema.prisma). Key invariants enforced by the database, not just code:

- `Lead (organizationId, placeId)` unique — one row per business (FR-7)
- `CallAttempt (leadId, attemptNumber)` unique, `attemptNumber` 1 or 2 — never a third call (FR-23)
- `CallAttempt.idempotencyKey`, `vapiCallId` unique — no duplicate dial or webhook effect (NFR-1)
- `Meeting.calendarEventId`, `Meeting.callAttemptId` unique — no double booking
- `DoNotCall (organizationId, phone)` unique (FR-24)
- Every table carries `organizationId` (one seeded row in v1)

pgvector: the first migration runs `CREATE EXTENSION IF NOT EXISTS vector;` and an HNSW index on `Service.embedding` (cosine).

## 12. Configuration and secrets

All configuration is read once from environment variables, validated by a Zod schema in `apps/api/src/config/`; the process refuses to start if a required value is missing. Full list: [`.env.example`](../.env.example). Operator settings that change at runtime (calling hours, caps, booking rules, models, retention) live in the `Settings` table and will be edited on the dashboard (Settings page, #25; today only the seed writes them).

## 13. Errors, logging, observability

- Outside calls: 3 retries, exponential backoff with jitter, timeout per adapter (NFR-1).
- Lead failures store `failedStep` + `error`; the dashboard shows a retry button (FR-32).
- Structured JSON logs with `campaignId`, `leadId`, `attemptId` on every line (NFR-10). Logger: pino, JSON lines, phones masked to the last 4 digits ([ADR-0014](adr/0014-pino-logger-env-before-di.md)).
- `GET /health` is HazelJS's built-in liveness probe (`{ status: "alive", timestamp }`) and is never extended. Database, worker heartbeat (written each loop), tunnel reachability and Lightpanda are registered as HazelJS health checks with `app.registerHealthCheck({ name, check, critical })` and reported by `GET /ready` (NFR-10). `/ready` answers 200 only when its overall status is `healthy`: any `degraded` check — including HazelJS's built-in `memory` (heap > 500 MB) and `eventLoop` (lag > 100 ms) checks — or an unhealthy critical check gives 503. The `health` policy therefore reads the individual `db`, `worker` and `tunnel` results, not the status code. Built today: the `db` check only; the worker, tunnel and Lightpanda checks come with the call path.
- Run timeline per campaign from HazelJS's timeline store (FR-35; roadmap, #30).

## 14. Security

- Dashboard and API bind to 127.0.0.1. Roadmap (#35, #28): only the tunnel's 3 paths will be public, each verified by shared secret; today nothing is public.
- Secrets only in `.env` (git-ignored); Claude Code is denied reading it (`.claude/settings.json`).
- No real lead data, recordings or transcripts in Git; fixtures are fictional.
- CI runs gitleaks on every pull request.
- The plain GET of the website reader never connects to a private, loopback or link-local address; Lightpanda renders are checked but not pinned (accepted risk, ADR-0004, #94; §5.2, Website address check).

## 15. Testing strategy

| Level       | Tool                               | What                                                                  | Gate                                         |
| ----------- | ---------------------------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| Unit        | Jest                               | `scoring/`, policies, phone/URL normalizers, slot math, attempt rules | Coverage ≥ 80% on scoring + adapters (NFR-9) |
| Integration | Jest + Postgres in Docker          | Repositories, pipeline steps with fake adapters, webhook handler      | Every PR                                     |
| Agent       | `@hazeljs/testing` `describeAgent` | Agents call the right tools; outputs pass Zod                         | Every PR                                     |
| Eval        | `evals/` runner                    | 10 fictional clinics: catalog-only solutions, no invented evidence    | Every PR touching agents or prompts          |
| End-to-end  | Demo mode script                   | One campaign from create to logged call result                        | End of every cycle                           |

Built today: unit, integration and agent tests (91 suites, 1,065 tests on 29 Nov 2026). The eval set is roadmap (#21), and the end-to-end demo run is manual and ends at the solution (README quick start).

## 16. HazelJS features used (for the submission)

The four direct HazelJS packages are pinned at 2.1.3 in `apps/api/package.json` (ADR-0001).

**Installed and used:**

- `@hazeljs/core`: modules, DI, controllers (`app.module.ts`, `modules/`); the `/health` and `/ready` probes built into `HazelApp` (`bootstrap.ts`), with the `db` check registered in `server.ts`.
- `@hazeljs/agent`: `AgentGraph` with function nodes, and `createSqlDurableRunStore`, through which our lead graph code writes each run's status and one checkpoint per node; `AgentGraph.execute()` in 2.1.3 neither writes to a run store nor resumes (`pipeline/lead.graph.ts`); `AgentRuntime`, `@Agent` and `@Tool` (`agents/solution.agent.ts`); the `LLMProvider` interface (`llm/gated-llm.provider.ts`).
- `@hazeljs/testing`: `describeAgent`, `bindAgentSuite` (`agents/solution.agent.spec.ts`).

**Installed, not used:** `@hazeljs/eval`, a direct dependency only because `@hazeljs/agent` cannot be imported without it (ADR-0001); `@hazeljs/rag`, `@hazeljs/prompts` and `@hazeljs/resilience`, installed automatically as peers of `@hazeljs/agent` and never imported.

**Planned, not built:**

- Durable HITL approval with `requiresApproval`, durable suspend and `approveAndResume`, part of `@hazeljs/agent` (#23, `v0.3.0` milestone; see §5.3 for the repeated-call problem).
- `@hazeljs/agent-gatekeeper` and `PolicyEngine` for the call policies in section 7 (#26); not installed.
- The run timeline view (FR-35, #30).
- `@hazeljs/rag`, only if the Cycle 2 spike picks its pgvector store over our repository (#18); today it is only an unused peer (above).

**Not used:** `@hazeljs/ai`. LLM calls go through `@anthropic-ai/sdk` behind `LlmPort` (ADR-0006).

## 17. Known unknowns (tracked as PRD open questions)

Q1 PTA obligations · Q2 Vapi price · Q3 calling number/provider · Q4 Cloudflare DNS · Q5 final catalog · Q6 areas · Q7 meeting hours · Q8 alert channel · Q10 retention. None blocks Cycle 1.
