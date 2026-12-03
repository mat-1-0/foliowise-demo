# Architecture

What is built, as built. The design is in `MASTER_SPECIFICATION.md`; the plan in
`docs/MILESTONES.md`. Split by area on 2026-11-24 (A-001 workflow item, D-023): each area's
notes live in its own file under `docs/architecture/`, so stages built in parallel append to
different files. A new area gets a new file and a line here.

| Area | File | What it covers |
|---|---|---|
| Skeleton and tooling (S0) | `docs/architecture/skeleton-and-tooling.md` | the package layout, `uv`, the gate script, the privacy check and the hook |
| Data model (M1.1) | `docs/architecture/data-model.md` | the migration runner, the schema, money stored exactly, the paper pot kept apart, the data folder |
| Rules and fees (M1.2; M3.2's foreign taxes) | `docs/architecture/rules-and-fees.md` | Swiss rules and Swissquote's fee schedule as data, the cost calculators, the rounding module |
| Goals, manual entry and the CLI (M1.5) | `docs/architecture/goals-and-cli.md` | the goals profile, manual entry and correction, the command line |
| Market data (M2.1 to M2.4) | `docs/architecture/market-data.md` | the adapter interface, cache and fallback chains, the sources, the universe, mapping, coverage |
| Positions, cash and FX (M1.4) | `docs/architecture/positions.md` | positions by average cost, cash, FX to CHF, the three pots, the valuation series |
| Import (M1.3a, M1.3b) | `docs/architecture/import.md` | the `.xlsx` reader, the owner's Swissquote documents, opening entries, the counts-only checks |
| Performance (M3.1) | `docs/architecture/performance.md` | time- and money-weighted returns, the IRR solver, benchmarks |
| Risk and valuation (M3.3a) | `docs/architecture/risk-and-valuation.md` | volatility and the one drawdown function on the flow-adjusted index, concentration, currency exposure, correlation; valuation and quality figures per stock, missing where absent |
| Goal projection, dealer check and tax estimate (M3.4) | `docs/architecture/goals-and-tax.md` | the seeded Monte Carlo of the goals profile as a range, its assumptions as data; the five safe-harbour criteria on real trades, the warning before a trade crosses one; the tax estimate and the advice to see a tax adviser |
| Allocation and rebalance (M3.2) | `docs/architecture/allocation.md` | allocation against target, drift, rebalance trades net of costs |
| Morning-brief export (M3.5) | `docs/architecture/brief-export.md` | the Daily Brief file, its guard, the opt-in send, the news feed, the ticker lookup |
| The trading half (M4.1) | `docs/architecture/trading.md` | setups as data files, the rules, the signal engine with no look-ahead, dated facts only |
| The MCP server and tools (M5.1) | `docs/architecture/mcp.md` | the stdio server on the official SDK, the core read tools on the analytics functions, the write tools with their refusals (evidence, risk limits, the owner's confirmation), migration 0006 |
| The window (M6.1) | `docs/architecture/web.md` | the FastAPI server on 127.0.0.1, pywebview with the browser fallback, pages, the display function, the stylesheet, the chart library, live refresh |
| Journal outcomes (M7.2) | `docs/architecture/journal.md` | each recommendation against its benchmark over its horizon, computed on read; "too early"; total or price return; what the owner did |
| Scheduled jobs (M7.1) | `docs/architecture/schedules.md` | `export-brief` daily and the weekly brief on Sundays as Task Scheduler tasks, the logged wrapper, the weekly run's allowed tools, the owner-run install command |
