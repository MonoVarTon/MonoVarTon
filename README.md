# Aliaksei Choshau

**AI-Native Engineer · Coding-Agent Workflows · MCP · Evals**

Minsk, Belarus · open to relocation to Montenegro (hybrid) and to remote work
[hello@369aether.net](mailto:hello@369aether.net) · [LinkedIn](https://www.linkedin.com/in/aliaksei-choshau-43a61810b/)

I ship and verify software built with coding agents. I work inside my own harness: an orchestrator skill with subagents, MCP tools, gated execution loops and a lesson log, and I measure what each change improves.

## Projects

- **[Mecenai](https://github.com/MonoVarTon/mecenai)**: multi-tenant AI sales concierge and MCP server for artists and galleries. In production on [budzko.art](https://budzko.art); listed in the public MCP Registry. 59 pytest tests, CodeQL, an hourly deploy guard, and a model evaluation with a fix-and-rerun loop (see `docs/evals`).
- **[Robinhood Chain Builder](https://github.com/MonoVarTon/robinhood-chain-builder)**: read-only, block-pinned evidence tool for public EVM contracts, with explicit confirmed / not_detected / unknown states and a written scope of what it does not claim. Beta with payment verification; 51 tests. Live at [scan.369aether.net](https://scan.369aether.net).
- **[J.A.R.V.I.S. project assistant](https://github.com/MonoVarTon/jarvis-project-assistant)**: the public reference of my agent workflow: seven gates per task, a source-of-truth rule, mutation-checked tests, a lesson log.
- **[Moderated Live Operator](https://github.com/MonoVarTon/moderated-live-operator)**: fail-closed human-in-the-loop console. Errors and timeouts block output; operator approval gates, kill-switch, audit telemetry; 43 Vitest tests.
- **[Falcon Time Tracker](https://github.com/MonoVarTon/falcon-time-tracker)**: take-home assignment. DST-safe time tracking (23h and 25h days), migrations without data loss, 100+ pytest checks.
- **[Eggs-Of-Fortune](https://github.com/MonoVarTon/Eggs-Of-Fortune)**: 1st place, Minsk Blockchain Hackathon 2019.
- **[vial-backend](https://github.com/MonoVarTon/vial-backend)**: TON prototype. Contracts are compiled but not yet tested or audited, and the README says so.

## How I work

- Every task goes through gates: start, tooling audit, reconnaissance, review of outbound text, action, persistence, close-out.
- Claims about product state are checked against the repository, the code and the live service before anything else.
- Tests are mandatory and proven by deliberate mutation; hard decisions are cross-checked between two agents.
- No secrets in context, commit-author check before push, outbound messages only after approval.

## Contact

Email: [hello@369aether.net](mailto:hello@369aether.net) · LinkedIn: [aliaksei-choshau](https://www.linkedin.com/in/aliaksei-choshau-43a61810b/)
