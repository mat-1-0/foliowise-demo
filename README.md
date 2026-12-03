# FolioWise

**Personal finance** · started 24 November 2026 · Python · SQLite · MCP

### An investment advisor that can't place a trade.

A private, advisory-only investment tool. It imports my broker's statements, measures returns, risk, costs and tax, and lets my Claude app advise from the same figures.

## The problem

Broker statements, Swiss tax rules and fees make it hard to know how a portfolio is really doing after costs. And I wanted AI advice without giving AI the keys.

## Screenshots

![The Holdings tab on sample data: one table per half listing invented holdings named Demo, with quantity, latest close, value, cost, unrealised gain and weight, then cash and a total, and a footer saying FolioWise never places orders.](screenshots/02-holdings.webp)
*Holdings in each half, valued at the latest close (sample data)*

![The FolioWise window's Overview tab: totals in Swiss francs for a long-term half and a trading half, each half's return over the last three months and since the start, two line charts, and a table of the long-term half's allocation against its target. All holdings and figures are invented sample data.](screenshots/01-overview.webp)
*The window's overview of both halves, on sample data*

![One recommendation on sample data, to invest the next 800 francs of savings in a demo world equity fund: a trade table, a Why paragraph, an evidence table with source and date, a price chart marking when the buy was advised, and a side panel for the owner's decision and the outcome. The content is invented.](screenshots/03-recommendation.webp)
*A recommendation with its reasoning and dated evidence (sample data)*

![The Goals tab on sample data: a profile with horizon, risk tolerance, savings and target allocation; two invented goals with the share of simulated paths that reach each and the range of outcomes; and a chart of projected value up to 2041 with median and spread lines.](screenshots/04-goals-projection.webp)
*Goals and a projection that gives a range, not a forecast (sample data)*

![The Trading tab's risk limits on sample data, with invented holdings: bars for drawdown from peak, largest position and open positions against their limits, a note that a recommendation breaking a limit is refused, and a settings table for the drawdown lock, largest position, open positions, largest loss at the stop and a required stop and exit plan.](screenshots/05-trading-risk-limits.webp)
*The trading half's risk limits, enforced by code (sample data)*

## What it does

- **Imports the paperwork.** Reads Swissquote's contract notes and position exports, and re-imports safely.
- **Every number traceable.** Tax rules and fees live in dated, sourced data files. Exact decimals, one valuation path.
- **Real analytics.** Returns after costs, drift and rebalancing, risk, a Monte Carlo goal projection and a tax estimate.
- **Advice without access.** A local MCP server gives my Claude app read-only figures. Nothing places an order, and the code never calls a model.

## How it works

**Import** (broker documents) → **Value** (exact, in CHF) → **Analyse** (returns, risk, tax) → **Advise** (read-only, via MCP)

## Under the hood

FolioWise reads Swissquote's contract notes and position exports, keeps exact decimal accounts in SQLite, and values the portfolio against my goals. Swiss tax rules and the broker's fee schedule live in dated, sourced data files, so every number can be traced.

On top sit time- and money-weighted returns after costs, drift and rebalancing, risk figures, a Monte Carlo goal projection and a tax estimate. A local MCP server gives my Claude app read access to the figures. Nothing in it places or prepares an order, and no code in it calls a model. It reached v1.0 in two days.

## By the numbers

| | |
|---|---|
| **2 days** | first commit to v1.0 |
| **275** | commits |
| **201** | names in the trading universe |
| **0** | orders it can place |

## In this repository

- [ARCHITECTURE.md](ARCHITECTURE.md): the map of how FolioWise is built, area by area. Every screenshot uses invented sample data; no real holdings appear anywhere.

## About this repository

This is a public showcase. The source code lives in a private repository; this repo shows what the project delivers: screenshots, sample outputs and release notes.

More on the project: [https://portfolio.mat2s.com/projects/foliowise/](https://portfolio.mat2s.com/projects/foliowise/)

Built by Mat ([GitHub](https://github.com/mat-1-0)). All rights reserved unless a LICENSE file says otherwise.
