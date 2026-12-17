# ETF Quant Research Lab — System Architecture

> Status: Proposed architecture for review  
> Version: 0.1  
> Product baseline: `docs/PRODUCT_REQUIREMENTS.md`  
> Scope: V1 daily-K-line research and historical backtesting; no live trading.

## 1. Architecture goals

The architecture is organized around the three product goals:

1. Construct a clean ETF research universe.
2. Produce reusable longitudinal and cross-sectional data/features.
3. Support research and backtesting on the same underlying data and feature definitions.

The design favors a small, single-project codebase and file-based market data. It avoids introducing distributed services, a data warehouse, or a live-trading service in V1.

## 2. High-level architecture

```mermaid
flowchart TD
    A[External ETF data sources] --> B[Data ingestion]
    B --> C[Validation and normalization]
    C --> D[(Market data files)]
    E[ETF metadata + blacklist] --> F[ETF universe builder]
    D --> G[Longitudinal feature calculation]
    F --> G
    G --> H[Cross-sectional feature calculation]
    H --> I[(Feature snapshots)]
    I --> J[Research]
    I --> K[Backtest]
    D --> J
    D --> K
    J --> L[Research results]
    K --> M[Backtest results]
    L --> N[Web UI / reports]
    M --> N
```

Core rule: **Research and Backtest consume the same feature definitions and feature snapshots/calculation services.** Neither module should reimplement indicators or ranking logic independently.

## 3. Application shape

V1 is one repository and one application, not a monorepo/workspace.

Proposed runtime responsibilities:

- **Web/API:** Hono provides HTTP APIs for the UI, data status, research runs, and backtest runs.
- **Metadata database:** Prisma + SQLite stores ETF metadata, universe snapshots/configuration, task/run metadata, and compact result indexes.
- **Local worker:** executes ingestion, validation, feature generation, research jobs, and backtests outside request handlers.
- **Web UI:** plain HTML + JavaScript or Vue without requiring a complex frontend build pipeline. Final choice can be confirmed during implementation planning.
- **Quant calculations:** TypeScript modules; use the agreed `trading-signals` library for standard technical indicators where appropriate.

No always-on distributed queue or separate microservices are required in V1. A lightweight persisted job/run state is sufficient for the local worker.

## 4. Suggested project structure

```text
etf-lab/
├── docs/
│   ├── PRODUCT_REQUIREMENTS.md
│   └── SYSTEM_ARCHITECTURE.md
├── data/
│   ├── market/
│   │   └── kline/
│   │       └── {etf-code}.json
│   ├── features/
│   │   └── daily/
│   │       └── {etf-code}.json
│   └── exports/
├── prisma/
│   └── schema.prisma
├── src/
│   ├── api/
│   ├── app/
│   ├── data/
│   │   ├── sources/
│   │   ├── ingestion/
│   │   ├── validation/
│   │   └── repositories/
│   ├── universe/
│   ├── features/
│   │   ├── longitudinal/
│   │   ├── cross-sectional/
│   │   └── definitions/
│   ├── research/
│   ├── backtest/
│   │   ├── engine/
│   │   ├── portfolio/
│   │   └── metrics/
│   ├── worker/
│   └── shared/
├── web/
├── prisma/
├── package.json
└── ...
```

This is a logical structure, not a requirement to create every directory immediately. Keep modules inside one project and avoid workspace/package boundaries.

## 5. Data architecture

### 5.1 ETF metadata and universe

ETF metadata contains the fields required to identify and filter funds, including:

- ETF code and name.
- Tracking underlying/index name and code.
- Latest fund scale.
- Product category/type and any fields needed for exception rules.
- Data source and update timestamp.

Universe construction order:

1. Load the latest ETF metadata snapshot.
2. Apply blacklist exclusions.
3. Apply minimum-scale and product-type eligibility rules, including configured exceptions.
4. Group remaining ETFs by normalized tracking-underlying identity.
5. Keep the largest-scale ETF in each group.
6. Persist the resulting universe snapshot and the inclusion/exclusion reason for each candidate.

The current V1 baseline is scale >= CNY 300 million, exclusion of bond and short-term bond ETFs, plus explicitly configured special overseas-index exceptions. Exact blacklist entries and exception codes belong in configuration/data, not hard-coded across business logic.

The universe is based on the current eligible pool. Backtest and research outputs must disclose survivorship/look-ahead bias; V1 does not reconstruct historical universe membership.

### 5.2 Daily K-line storage

- Keep the complete available daily history for each ETF in **one JSON file per ETF**.
- Suggested path: `data/market/kline/{etf-code}.json`.
- Store trading date, OHLC, volume, and amount.
- Volume unit is shares; amount uses the source's documented currency unit.
- Use forward-adjusted OHLC consistently for features and simulated trades.
- Retain source/provenance and adjustment metadata sufficient to audit refreshes.
- K-line available dates define the available trading dates; do not add a separate trading-calendar dependency in V1.

A K-line repository abstraction should hide file layout from feature, research, and backtest modules.

### 5.3 Feature storage

Persist reusable **daily base features**, including stage returns and other foundational derived fields.

Suggested path: `data/features/daily/{etf-code}.json`.

Each row represents one ETF on one trading date. It may contain:

- Longitudinal/base fields computed from that ETF's own K-line history.
- Cross-sectional fields computed by comparing the ETF with the selected universe on that same date.

Generation is a two-step process:

1. Calculate longitudinal fields for every ETF/date.
2. For each date, calculate cross-sectional fields across the eligible universe, then write the resulting daily feature rows back into each ETF's feature file.

This keeps the primary feature record aligned to the concept: **one ETF, one date, one feature record**, while still supporting cross-sectional analysis.

Standard technical indicators (for example MA, MACD, RSI, Bollinger Bands, ATR) are **not persisted as a large precomputed indicator dataset in V1**. Calculate them through shared indicator services when research, charting, or backtesting needs them. Avoid duplicate implementations; use `trading-signals` where its definitions match the project's specification.

Feature definitions must document formula, lookback, warm-up/missing-value behavior, input price basis, and the earliest date on which the value is available. Persisted feature files should include a schema/definition version so changes can trigger controlled regeneration.

## 6. Core module responsibilities

### ETF Universe

- Normalize tracking-underlying identity.
- Apply blacklist and eligibility rules.
- Select the largest eligible ETF per underlying.
- Produce an auditable universe snapshot and exclusion reasons.

### Data Ingestion and Validation

- Fetch ETF metadata and historical daily K-lines.
- Normalize provider responses into internal schemas.
- Validate required fields, date uniqueness/order, numeric ranges, missing dates, and suspicious OHLC/volume/amount values.
- Make ingestion idempotent and safe to rerun.
- Record source, fetch time, validation outcome, and errors.
- Do not silently overwrite valid history with incomplete or invalid responses.

### Feature Engine

- Own feature definitions and shared calculation functions.
- Generate persisted daily base features.
- Generate cross-sectional fields date by date.
- Provide on-demand technical-indicator calculations.
- Ensure research and backtest use the same implementation.

### Research

- Select universe snapshot, period, features, and research question.
- Calculate feature distributions, forward-return groupings, correlations, rankings, and rotation statistics.
- Record parameters, data/feature versions, sample coverage, and known biases.
- Export reproducible tables and reports.

### Backtest

- Consume K-lines, universe snapshot, shared features, and strategy configuration.
- Run a daily event-driven simulation.
- Keep strategy state isolated and retain per-strategy and portfolio-level results.
- Record orders, fills, holdings, cash, fees, and equity curve.
- Never place real orders.

### Web/API and Worker

- API validates requests and creates durable run/task records.
- Worker performs long-running data/research/backtest work.
- UI reads task status and persisted results; requests should not run large calculations synchronously.

## 7. Backtest execution contract

The following previously agreed execution assumptions should be treated as the V1 baseline and carried into the detailed backtest specification:

- Daily cycle; event-driven engine.
- Use forward-adjusted OHLC for indicators and simulated trades.
- A signal generated from T-day close is executed at T-day close using that close price.
- Zero-volume ETF cannot trade.
- Limit-up does not block trading; no separate limit-down rule.
- Across ETFs, process sells before buys; buys follow strategy priority.
- Insufficient cash permits partial fills.
- Buy quantity is in 100-share lots.
- Fee rate is 0.01% (万一), with minimum fee CNY 0.20.
- No full dividend/share-change simulation.
- Multiple strategies may run in one portfolio; conflict resolution is weighted, allocation is dynamic, and each strategy has isolated state.
- Retain per-strategy returns/holdings/trades as well as overall portfolio results.

The same-close signal/execution convention is an explicit simulation assumption and must be clearly disclosed in results; it should not be mistaken for a guarantee of real-world fillability.

## 8. Main data flows

### Daily data update

1. Fetch latest ETF metadata and K-lines.
2. Normalize and validate provider data.
3. Update per-ETF K-line files safely.
4. Rebuild the current ETF universe snapshot.
5. Recalculate affected longitudinal base features.
6. Recalculate cross-sectional features for affected dates.
7. Mark data/feature generation status and surface validation errors.

### Research run

1. User selects a universe snapshot, period, and research analysis.
2. Research service loads K-lines and shared features.
3. It calculates requested statistics and optional on-demand indicators.
4. It stores parameters, versions, coverage, results, and report artifacts.

### Backtest run

1. User selects strategy configuration, period, and universe snapshot.
2. Backtest loads the same K-lines and feature services used by research.
3. Daily engine generates signals and simulates orders/fills.
4. It stores equity, positions, trades, fees, metrics, and reproducibility metadata.

## 9. Persistence boundary

Use SQLite for relational metadata and run management, not as the primary store for the full daily K-line history.

| Data | V1 storage |
|---|---|
| ETF metadata and latest scale | SQLite |
| Blacklist and universe configuration/snapshots | SQLite and/or versioned config files; final choice in data-model design |
| Full daily K-line history | One JSON file per ETF |
| Persisted daily base features | One JSON file per ETF |
| Technical indicators | Calculated on demand; not persisted as a full dataset |
| Research/backtest run metadata and compact metrics | SQLite |
| Large research exports and detailed result artifacts | Files under data/exports or a dedicated result directory |

All repositories should expose interfaces so storage details can change without coupling calculation logic to file paths or Prisma models.

## 10. Non-functional requirements

- Deterministic results for the same data snapshot, feature definitions, and parameters.
- Idempotent ingestion and feature generation.
- Validation failures are visible and do not silently corrupt stored data.
- Long-running work is handled by the worker, not API request threads.
- Research/backtest runs retain enough metadata to reproduce them.
- Data and calculation versions are traceable.
- V1 remains runnable locally without cloud infrastructure.
- No live-trading credentials or broker integration.

## 11. Proposed implementation sequence

1. Project skeleton, configuration, SQLite/Prisma, and worker entry point.
2. ETF metadata ingestion, blacklist, universe selection, and audit output.
3. Daily K-line ingestion, validation, and per-ETF JSON storage.
4. Longitudinal base-feature generation and persistence.
5. Cross-sectional feature generation and persistence.
6. Shared on-demand technical-indicator service.
7. Research analysis runner and reproducible report output.
8. Daily event-driven backtest engine using the shared feature layer.
9. API and web UI for data status, research, and backtest results.

Do not create implementation issues until this architecture and the detailed data/feature/backtest specifications have been reviewed and approved.
