<div align="center">

# Udit Singh Chauhan

**Software Engineer · Backend & AI Systems**

I build backend systems whose correctness can be checked, not just claimed.

Delhi NCR, India · B.Tech IT, ABES Engineering College (2027)

[Portfolio](https://udit-singh.vercel.app/) &nbsp;·&nbsp;
[Email](mailto:uditsinghchauhan720@gmail.com) &nbsp;·&nbsp;
[LinkedIn](https://www.linkedin.com/in/udit-singh-31382137a/) &nbsp;·&nbsp;
Available immediately for internships and full-time roles in backend and AI systems, India or remote

</div>

<br>

- **7 merged pull requests** in open-source products, [Twenty](https://github.com/twentyhq/twenty) and [Corsair](https://github.com/corsairdev/corsair), mostly in their MCP and integration layers.
- **4 live products**, each with CI, a demo that needs no sign-up, and a README that states its limits.
- **End-to-end ownership:** from the matching loop and the write-ahead log to the agent loop, CI and the deploy.

---

## Featured work

### [MarketLab](https://github.com/UditSinghChauhan/MarketLab) — a stock exchange you can watch work

A price-time priority matching engine, a Postgres write-ahead command log with exact replay, and a trading terminal that traces every order down to the microsecond.

- **Deterministic engine.** Limit, market and stop orders, partial fills, stop cascades and self-trade prevention. About 700k commands/s in the engine alone, on one core.
- **Invariants under test.** Property-based tests check after every random command that money is conserved and the book never crosses. The live server re-runs the audit on every health check.
- **Durable through replay.** Commands are logged before they're applied, so a restart replays to the identical state. One writer is enforced by a database lock that deploys hand over between instances.
- **Verifiable by anyone.** The [replay page](https://udit-singh.vercel.app/demo/marketlab-replay) re-runs the session in your browser and compares state hashes with the server.

**[Live demo](https://udit-singh.vercel.app/demo/marketlab)** &nbsp;·&nbsp; [9 ADRs](https://github.com/UditSinghChauhan/MarketLab#design-decisions) &nbsp;·&nbsp; [Architecture](https://github.com/UditSinghChauhan/MarketLab#architecture)

`TypeScript` `Fastify` `PostgreSQL` `SSE` `React 19` `fast-check` `Playwright`

<a href="https://udit-singh.vercel.app/demo/marketlab"><img src="https://raw.githubusercontent.com/UditSinghChauhan/MarketLab/main/docs/screenshots/terminal.png" alt="MarketLab trading terminal: candlestick chart, order book, order ticket and positions" width="100%"></a>

### [Scout](https://github.com/UditSinghChauhan/scout-agent) — a research agent that has to show its sources

Give it a company and a reason (sales, competitor analysis, interview prep). It plans research around that purpose, cites every claim, verifies its own output, and reuses what earlier runs learned.

- **Hand-written state machine, no agent framework.** Plan → Execute ⇄ Critique → Synthesize → Verify → Reflect, with a budget on every loop.
- **Verification in code.** Every claim must cite collected evidence, and every number must appear in a cited snippet. Claims that can't be fixed go to *Unknowns*, never into the brief.
- **Memory across runs.** Verified facts, source-reliability scores and Reflexion-style lessons. On a repeated question, tool calls fell in all 6 measured pairs (median 4 fewer); LLM calls and tokens did not fall every time.
- **Runs on free tiers.** A Groq and Gemini router with failover and a quota ledger. Recorded runs replay offline byte for byte. Page fetches are guarded against SSRF.

**[Live demo](https://scout-agent-bcqfwi4o8mgdxqc3ydjrex.streamlit.app/)** &nbsp;·&nbsp; [Architecture](https://github.com/UditSinghChauhan/scout-agent/blob/main/docs/architecture.md) &nbsp;·&nbsp; [Evals](https://github.com/UditSinghChauhan/scout-agent/blob/main/evals/results.md)

`Python` `Pydantic` `SQLite` `Groq` `Gemini` `Streamlit` `pytest` `mypy --strict`

### [CareerRadar](https://github.com/UditSinghChauhan/CareerRadar) — ten fresher roles a day, each with its reason

Ingests postings from public ATS and job-board APIs, decides which a final-year student can apply to, and ranks ten a day.

- **Ingestion from 14 providers** on a six-hourly sync. Stale-job sweeps can't mistake a provider outage for mass closures.
- **A deterministic relevance classifier** built from live-data measurements. Every bug found in real postings is now a verbatim regression test.
- **A measured ranking fix.** A day-seeded tie-break replaced a queue that served the same ten rows forever.
- **A contract-first API.** OpenAPI 3.1 generates the Zod validators and React Query hooks. 1,146 Vitest tests and 12 Playwright specs.

**[Live app](https://udit-singh.vercel.app/demo/careerradar)** &nbsp;·&nbsp; [Read-only demo](https://udit-singh.vercel.app/demo/careerradar-demo) &nbsp;·&nbsp; [Engineering decisions](https://github.com/UditSinghChauhan/CareerRadar#engineering-decisions)

`TypeScript` `Express 5` `PostgreSQL` `Drizzle` `Clerk`

### [Bridge](https://github.com/UditSinghChauhan/Bridge) — video calls that end with a written recap

- **Peer-to-peer WebRTC media.** Socket.IO room state is authenticated with the access token, and reconnects never duplicate a participant.
- **Authorization on the server.** Host-only actions return `403` to anyone else; hiding the button is not the protection.
- **Hardened sessions.** Rotating refresh tokens in HTTP-only cookies, CSRF checks on refresh, per-device sessions.
- **Deterministic recaps** with owners and due days. The browser demo runs the same code, and a parity test fails the build if the two disagree.

**[Live app](https://bridgefrontend.onrender.com)** &nbsp;·&nbsp; [Demo](https://bridgefrontend.onrender.com/demo) &nbsp;·&nbsp; [Case study](https://github.com/UditSinghChauhan/Bridge/blob/master/docs/CASE_STUDY.md)

`TypeScript` `Express` `MongoDB` `Socket.IO` `WebRTC`

---

## Open source

Merged upstream:

| Project | PR | Change |
| --- | --- | --- |
| Twenty | [#26892](https://github.com/twentyhq/twenty/pull/26892) | Opt-in direct tool mode (`?mode=direct`) for the MCP server |
| Twenty | [#27310](https://github.com/twentyhq/twenty/pull/27310) | Marks database read tools as read-only in direct mode (from [#27133](https://github.com/twentyhq/twenty/issues/27133), an issue I filed) |
| Twenty | [#27345](https://github.com/twentyhq/twenty/pull/27345) | MCP create-tool schemas stop requiring fields the server already defaults |
| Twenty | [#28821](https://github.com/twentyhq/twenty/pull/28821) | Nested task-item content no longer leaks into Markdown code blocks |
| Corsair | [#2240](https://github.com/corsairdev/corsair/pull/2240) | Square integration plugin |
| Corsair | [#2224](https://github.com/corsairdev/corsair/pull/2224) | Mistral AI integration plugin |
| Corsair | [#1993](https://github.com/corsairdev/corsair/pull/1993) | Gmail listing no longer drops stored messages and labels |

In review: [TraceRoot #2717](https://github.com/traceroot-ai/traceroot/pull/2717), [#2687](https://github.com/traceroot-ai/traceroot/pull/2687).

---

## How I work

- **Correctness is checked by code.** That means property tests, deterministic verifiers in front of LLMs, and parity tests between server and browser.
- **Decisions are written down,** with the measurements behind them and the limits they leave.
- **Measure, then claim.** Benchmarks say exactly what they time, and eval numbers report their sample size.
- **Trust boundaries live on the server.** Authorization, validation, rate limits and SSRF guards never depend on the UI.

---

## Toolbox

**Languages** &nbsp; TypeScript · Python · SQL · JavaScript · C++<br>
**Backend** &nbsp; Node.js · Fastify · Express · REST · OpenAPI 3.1 · SSE · Socket.IO · WebRTC<br>
**Data** &nbsp; PostgreSQL · Drizzle · MongoDB · SQLite<br>
**AI systems** &nbsp; LLM agents (plan-and-execute, ReAct, Reflexion) · MCP · evals · Groq · Gemini<br>
**Testing** &nbsp; Vitest · fast-check · pytest · Playwright · axe<br>
**Infra** &nbsp; Docker · GitHub Actions · Render · Neon · Vercel · Linux

---

## More work

- **[ASSAY](https://github.com/UditSinghChauhan/razorpay-finance-controller)** is a settlement-reconciliation controller, started as a Razorpay AI Buildathon 2026 entry. It matches the gateway report, the bank statement and the merchant ledger into a hash-chained, double-entry shadow ledger, and abstains with a machine-checkable certificate when the evidence allows more than one allocation. The language model only explains decisions; it never decides an allocation or books an entry. 3,702 tests, and the same input replays to the same ledger root hash.
- **[Nexus](https://github.com/UditSinghChauhan/Nexus-git)** is a Git-style version control system built from scratch, with no git binary and no libgit2. It has SHA-256 content-addressed storage, a commit DAG with BFS merge-base and three-way merge, and an LCS diff engine.
- **[Syllora](https://github.com/UditSinghChauhan/syllora-edtech)** is a full-stack EdTech marketplace with 36 REST endpoints, three-role RBAC, OTP email verification and HMAC-verified payments. ([live](https://syllora-edtech.vercel.app))
