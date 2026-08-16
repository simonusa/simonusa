# Simon

I build agentic systems: LLM-driven applications that plan, call tools, and run unattended.

My background is in low-latency trading systems, quantitative asset management, and technology consulting for Fortune 500 clients. That shapes how I approach agents. Determinism, auditability, and failure semantics are not afterthoughts when your system moves money.

## Agent certification

Not whether a run finished, but whether it behaved as specified.

- **Contract-vs-evidence verdicts.** Judge each run against the event stream it actually produced, not against its own summary of what it did.
- **Conformance test tiers.** Invariant backfills that keep a pattern catalog enforceable as it grows.
- **Enforcement-miss detection.** Find the runs where a rule should have fired and did not.

## Also working on

- **An open-core agent compiler.** Announcement soon.
- **Local-first execution.** No external dependencies, full audit trail.
- **Deterministic, replayable workflows.** Same inputs, same trace, every time.

## Open source

I contribute upstream to the agent tooling I depend on, mostly reliability and failure-semantics work.

- **[OpenClaw](https://github.com/openclaw/openclaw):** [#75873](https://github.com/openclaw/openclaw/pull/75873) exempt tool-execution timeouts from model fallback · [#62682](https://github.com/openclaw/openclaw/pull/62682) distinguish terminal aborts from retryable failures
- **[AG-UI](https://github.com/ag-ui-protocol/ag-ui):** diagnosed a state-accumulation bug breaking multi-batch `STATE_DELTA` streams ([#1720](https://github.com/ag-ui-protocol/ag-ui/issues/1720)) and opened the fix ([#1721](https://github.com/ag-ui-protocol/ag-ui/pull/1721))
- **[deepagents](https://github.com/langchain-ai/deepagents)** and **[Claude Code](https://github.com/anthropics/claude-code):** API-design and bug reports

## Projects

- **[simons-claude-training](https://github.com/simonusa/simons-claude-training):** single-file study app for the Claude Certified Architect track. Modules, flashcards, quizzes, a 60-item mock exam, persistent progress with export and import. No dependencies, no build step.

## Interests

Multi-agent orchestration · durable scheduling · eval harnesses for non-deterministic systems · `Python` · `TypeScript`

---

BS Computer Science, USC · MS Financial Economics, Columbia Business School

