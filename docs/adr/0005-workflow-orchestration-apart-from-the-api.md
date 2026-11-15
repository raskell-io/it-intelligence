# 0005: Workflow orchestration is its own component, apart from the API

**Status:** accepted, 2026-11-15 (supersedes 0003)

**Context.** 0003 put a small workflow runner inside `itx serve`, so the reference would run with nothing but
PostgreSQL. That couples the control plane, whose job is to answer API and MCP calls quickly, to
distributed-systems work: claiming runs, heartbeats, retries, schedules. And the workflows this platform
needs are not only ingestion. Confirmations, primary declarations and the decisions behind them wait on
people, for hours or for weeks, through absences, reminders and email. That is the work of a workflow
orchestrator, and it belongs in the design, not in a corner of the API.

**Decision.** Orchestration is an intrinsic component with its own process. The API (`itx serve`) is the
control plane: it starts runs and reads their state, and never executes them. Workflows run in the
orchestrator (`itx worker`), which scales and fails independently of the API. The design names the role,
not a product: in production it is a durable workflow engine such as Temporal, Restate or [Aqueduct](https://github.com/raskell-io/aqueduct).
Aqueduct, a durable execution engine in Rust from the same author, is built for this kind of work: it
journals every step before it counts, waits for a person with a timeout (signals, and ids anyone outside
the engine can complete, with escalation when nobody answers), and runs steps on workers in any language
over gRPC or HTTP/JSON, so the steps here could stay in Go. It is young, and its own README asks not to
depend on it yet, so it is an option to evaluate, not the default. The reference
ships a minimal orchestrator over PostgreSQL behind the same contract (idempotent steps that pass only a
run id, retries with backoff, resume after a crash, schedules, runs visible at `/runs`), so it still runs
on a laptop with nothing else installed.

**Consequences.** Two processes instead of one: `itx serve` and `itx worker`, in docker compose and in the
Helm chart. `itx serve -with-worker` keeps the single process for local development. The minimal
orchestrator still cannot hold a workflow open for days waiting on a person: `ConfirmLink` and
`DeclarePrimary` start when a person acts, instead of waiting for them. That is the first thing a durable
engine adds, with signals and timers for approvals, reminders and escalation, and the move is mechanical:
the steps already have the shape of activities or handlers.
