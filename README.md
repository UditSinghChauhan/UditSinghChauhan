<div align="center">

# Udit Singh Chauhan

**Software Engineer · Backend & AI Systems**

I build backend systems whose correctness can be checked, not just claimed:<br>
deterministic engines, durable command logs, agents that cite every claim, and tests written to break them.

Delhi NCR, India · B.Tech IT, ABES Engineering College (2027)

[Email](mailto:uditsinghchauhan720@gmail.com) &nbsp;·&nbsp;
[LinkedIn](https://www.linkedin.com/in/udit-singh-31382137a/) &nbsp;·&nbsp;
Open to backend and AI-systems roles, India or remote

</div>

<br>

- **7 merged pull requests** in open-source products, [Twenty](https://github.com/twentyhq/twenty) and [Corsair](https://github.com/corsairdev/corsair), mostly in their MCP and integration layers.
- **4 live products**, each with CI, a demo that needs no sign-up, and a README that states its limits.
- Work end to end: matching loops, write-ahead logs, real-time transports, LLM agent loops, Postgres, CI and deploys.

---

## Featured work

### [MarketLab](https://github.com/UditSinghChauhan/MarketLab) — a stock exchange you can watch work

A price-time priority matching engine, a Postgres write-ahead command log with exact replay, and a trading terminal that traces every order down to the microsecond.

- **Deterministic engine.** Limit, market and stop orders, partial fills, stop cascades and self-trade prevention, in a pure TypeScript library: about 700,000 commands per second on one core (0.6 µs median).
- **Invariants that are tested, not assumed.** Property-based tests run thousands of random order sequences and check after every command that money is conserved and the book never crosses. The live server runs the same audit on every health check.
- **Durable through replay.** Every command is logged before it is applied, a restart replays to the identical state, a database lock enforces a single writer, and a deploy hands that lock from the old instance to the new one.
- **Anyone can verify it.** The [replay page](https://marketlab-app.onrender.com/replay) re-runs the whole session in your browser and compares state hashes with the server after every log entry.
- Nine architecture decision records, 87% unit line coverage, and Playwright and axe checks on every pull request.

**[Live demo](https://marketlab-app.onrender.com)** &nbsp;·&nbsp; [Design decisions](https://github.com/UditSinghChauhan/MarketLab#design-decisions) &nbsp;·&nbsp; [Architecture](https://github.com/UditSinghChauhan/MarketLab#architecture)

`TypeScript` `Fastify` `PostgreSQL` `Server-sent events` `React 19` `Vitest` `fast-check` `Playwright`

<a href="https://marketlab-app.onrender.com"><img src="https://raw.githubusercontent.com/UditSinghChauhan/MarketLab/main/docs/screenshots/demo.gif" alt="MarketLab: placing a limit order and tracing it in the engine inspector" width="100%"></a>

<br>

### [Scout](https://github.com/UditSinghChauhan/scout-agent) — a research agent that has to show its sources

Give it a company and a reason (sales, competitor analysis, interview prep). It plans research around that purpose, cites every claim, verifies its own output, and gets cheaper with every run.

- **Hand-written state machine, no agent framework.** Intake → Recall → Plan → Execute ⇄ Critique → Synthesize → Verify → Reflect, with a budget on every loop.
- **Verification in code.** Every claim must cite collected evidence, and every number must appear in a cited snippet. Claims that can't be fixed go to *Unknowns* instead of the brief.
- **Memory that pays for itself.** It stores verified facts, source-reliability scores and Reflexion-style lessons. Asked the same question twice, it reused twice the facts with 33% fewer tool calls and 24% fewer tokens (one measured pair).
- **Built to run on free tiers.** A Groq and Gemini router with failover and a daily quota ledger. Recorded runs replay offline and reproduce the brief byte for byte. Page fetches are guarded against SSRF, and web text is always treated as untrusted data.

**[Live demo](https://scout-agent-bcqfwi4o8mgdxqc3ydjrex.streamlit.app/)** &nbsp;·&nbsp; [Architecture](https://github.com/UditSinghChauhan/scout-agent/blob/main/docs/architecture.md) &nbsp;·&nbsp; [Evals](https://github.com/UditSinghChauhan/scout-agent/blob/main/evals/results.md)

`Python` `Pydantic` `SQLite` `Groq` `Gemini` `Streamlit` `pytest` `mypy --strict`

<br>

<table>
<tr>
<td width="50%" valign="top">

### [CareerRadar](https://github.com/UditSinghChauhan/CareerRadar)

**Ten fresher SDE roles a day, each with the reason it made the list.**

- Pulls from 14 ATS and job-board providers on a six-hourly sync. Its stale-job sweeps can't mistake a provider outage for mass closures.
- A deterministic relevance classifier built from live-data measurements. Every bug found in real postings is now a verbatim regression test.
- A measured fix for a ranking that served the same ten rows forever: a day-seeded tie-break.
- An OpenAPI 3.1 contract generates the Zod validators and React Query hooks. 1,146 Vitest tests and 12 Playwright specs.

**[Live app](https://careerradar-34ec.onrender.com/)** · [Read-only demo](https://careerradar-34ec.onrender.com/demo) · [Decisions](https://github.com/UditSinghChauhan/CareerRadar#engineering-decisions)

`TypeScript` `Express 5` `PostgreSQL` `Drizzle` `Clerk`

</td>
<td width="50%" valign="top">

### [Bridge](https://github.com/UditSinghChauhan/Bridge)

**Video calls for small teams that end with a written recap.**

- Peer-to-peer WebRTC media. Socket.IO room state is authenticated with the access token, and reconnects never duplicate a participant.
- Host controls are enforced on the server, which returns `403` to anyone else, not just hidden in the UI.
- Rotating refresh tokens in HTTP-only cookies, CSRF checks on refresh, per-device sessions.
- A rule-based recap with owners and due days. The browser demo runs the same code, and a parity test fails the build if the two disagree.

**[Live app](https://bridgefrontend.onrender.com)** · [Demo](https://bridgefrontend.onrender.com/demo) · [Case study](https://github.com/UditSinghChauhan/Bridge/blob/master/docs/CASE_STUDY.md)

`TypeScript` `Express` `MongoDB` `Socket.IO` `WebRTC`

</td>
</tr>
</table>

---

## Open source

Merged upstream:

| Project | Pull request | Change |
| --- | --- | --- |
| Twenty | [#26892](https://github.com/twentyhq/twenty/pull/26892) | Opt-in direct tool mode (`?mode=direct`) for the MCP server, prototyped and tested across MCP clients at the maintainers' request |
| Twenty | [#27310](https://github.com/twentyhq/twenty/pull/27310) | Marks database read tools as read-only in direct mode (a follow-up from an issue I filed, [#27133](https://github.com/twentyhq/twenty/issues/27133)) |
| Twenty | [#27345](https://github.com/twentyhq/twenty/pull/27345) | MCP create-tool schemas stop requiring fields the server already defaults |
| Twenty | [#28821](https://github.com/twentyhq/twenty/pull/28821) | Rich text: nested task-item content no longer leaks into Markdown code blocks |
| Corsair | [#2240](https://github.com/corsairdev/corsair/pull/2240) | Square integration plugin |
| Corsair | [#2224](https://github.com/corsairdev/corsair/pull/2224) | Mistral AI integration plugin |
| Corsair | [#1993](https://github.com/corsairdev/corsair/pull/1993) | Gmail: listing no longer drops stored messages and labels |

In review: [TraceRoot #2717](https://github.com/traceroot-ai/traceroot/pull/2717), [#2687](https://github.com/traceroot-ai/traceroot/pull/2687).

---

## How I work

- **Correctness is checked by code.** That means property tests for money conservation, a deterministic citation verifier in front of an LLM, and parity tests between server and browser.
- **Decisions are written down.** See MarketLab's [ADRs](https://github.com/UditSinghChauhan/MarketLab#design-decisions) and CareerRadar's [engineering decisions](https://github.com/UditSinghChauhan/CareerRadar#engineering-decisions), with the measurements that drove them.
- **Measure, then claim.** Benchmarks say exactly what they time, and eval numbers report their sample size.
- **Limits go in the README.** Every project lists what it doesn't do yet and why.
- **Trust boundaries live on the server.** Authorization, input validation, rate limits and SSRF guards run server-side. The UI is never the protection.

---

## Toolbox

| | |
| --- | --- |
| **Languages** | TypeScript, Python, SQL, JavaScript, C++ |
| **Backend** | Node.js, Fastify, Express, REST, OpenAPI 3.1, server-sent events, Socket.IO, WebRTC |
| **Data** | PostgreSQL, Drizzle, MongoDB, SQLite |
| **AI systems** | LLM agents (plan-and-execute, ReAct, Reflexion), MCP, evals, Groq, Gemini |
| **Testing** | Vitest, fast-check, pytest, Playwright, axe |
| **Infra** | Docker, GitHub Actions, Render, Neon, Vercel, Linux |

---

## Earlier work

- **[Nexus](https://github.com/UditSinghChauhan/Nexus-git)** is a Git-style version control system built from scratch, with no git binary and no libgit2. It has SHA-256 content-addressed storage, a commit DAG with BFS merge-base and three-way merge, and an LCS diff engine.
- **[Syllora](https://github.com/UditSinghChauhan/syllora-edtech)** is a full-stack EdTech marketplace with 36 REST endpoints, three-role RBAC, OTP email verification and HMAC-verified payments. [Live](https://syllora-edtech.vercel.app).

<br>

<div align="center">

[Email](mailto:uditsinghchauhan720@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/udit-singh-31382137a/) &nbsp;·&nbsp; [GitHub](https://github.com/UditSinghChauhan)

</div>
