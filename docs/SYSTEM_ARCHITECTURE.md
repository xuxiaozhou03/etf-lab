# ETF Quant Research Lab — System Architecture

> Status: Proposed architecture for review
> Version: 0.2
> Product baseline: docs/PRODUCT_REQUIREMENTS.md
> Scope: GitHub-native daily-K-line research and historical backtesting; no live trading.

## 1. Architecture decisions

V1 follows a GitHub-native operating model:

- **ChatGPT (web)** is the primary research/development interface. It plans experiments, writes and modifies code/configuration, reviews results, and triggers workflows through GitHub.
- **GitHub repository** is the source of truth for source code, configuration, accepted input data, persisted base features, and reproducible outputs.
- **GitHub Actions** is the cloud execution and orchestration environment. All data synchronization, feature engineering, research, and backtesting run here.
- **GitHub Pages** is a static, read-only presentation layer for generated results.

The normal workflow does not require a local runtime. V1 does not include Hono, an API server, Prisma, SQLite, a local worker, a persistent service, or a Pages task-submission interface.

The repository is a **single project**, not a pnpm workspace or multi-package monorepo.

## 2. High-level architecture

~~~mermaid
flowchart TD
    U[User] --> C[ChatGPT web]
    C <-->|GitHub integration/API| G[GitHub repository]
    G --> W[GitHub Actions]
    W --> DS[Full data synchronization]
    DS --> V[Normalize and validate]
    V --> US[Build current ETF universe]
    US --> KD[(ETF metadata and full daily K-lines)]
    KD --> FE[Full feature engineering]
    FE --> FD[(Daily base feature files)]
    FD --> R[Research workflows]
    FD --> B[Backtest workflows]
    KD --> R
    KD --> B
    R --> RR[(Research result artifacts)]
    B --> BR[(Backtest result artifacts)]
    KD --> P[Pages site build/deploy]
    FD --> P
    RR --> P
    BR --> P
    P --> S[GitHub Pages: static read-only results]
    S --> C
~~~

The core rule is: **research and backtesting consume the same accepted data snapshot and shared feature definitions/calculation code.** Neither module may create its own competing implementation of common features.

## 3. Repository as the source of truth

The repository stores and versions:

- Application and quantitative calculation source code.
- Data-source configuration, ETF blacklist, and universe rules.
- Accepted ETF metadata and current universe snapshot.
- Complete available daily K-line history for selected ETFs.
- Persisted daily base features.
- Research experiment definitions/configuration and generated reports.
- Strategy source/configuration and backtest result artifacts.
- Run manifests and publication metadata.
- Static Pages source.

Generated data/results must be distinguishable from hand-maintained source/configuration. Actions should update generated paths only and must not overwrite source code or user-maintained configuration.

Repository size and Git history growth must be monitored because full historical K-lines, feature files, and run artifacts are versioned. If this becomes impractical, evaluate a compatible external object store in a later phase; do not add that infrastructure preemptively to V1.

## 4. Suggested project structure

~~~text
etf-lab/
├── .github/
│   └── workflows/
│       ├── data-sync.yml
│       ├── feature-engineering.yml
│       ├── research.yml
│       ├── backtest.yml
│       └── deploy-pages.yml
├── docs/
│   ├── PRODUCT_REQUIREMENTS.md
│   └── SYSTEM_ARCHITECTURE.md
├── config/
│   ├── data-sources/
│   ├── universe/
│   │   └── blacklist.json
│   └── experiments/
├── data/
│   ├── raw/
│   ├── market/
│   │   ├── etf/
│   │   └── kline/
│   │       └── {etf-code}.json
│   ├── universe/
│   │   └── current.json
│   └── features/
│       └── daily/
│           └── {etf-code}.json
├── src/
│   ├── data/
│   │   ├── sources/
│   │   ├── sync/
│   │   ├── normalization/
│   │   └── validation/
│   ├── universe/
│   ├── features/
│   │   ├── definitions/
│   │   ├── longitudinal/
│   │   ├── cross-sectional/
│   │   └── indicators/
│   ├── research/
│   │   ├── experiments/
│   │   └── reporting/
│   ├── backtest/
│   │   ├── engine/
│   │   ├── portfolio/
│   │   └── metrics/
│   └── shared/
├── research/
│   ├── experiments/
│   └── reports/
├── strategies/
├── results/
│   ├── manifests/
│   ├── research/
│   └── backtest/
├── site/
│   ├── index.html
│   ├── assets/
│   ├── research/
│   └── backtest/
├── package.json
└── ...
~~~

This is a proposed logical structure. Exact directory/file conventions can be finalized in module specifications. Keep one project and avoid workspace/package boundaries. The Pages site should consume generated JSON/Markdown/chart data and should not contain quantitative calculation logic.

## 5. GitHub Actions execution model

All computational work runs in GitHub Actions. Each workflow should support manual dispatch (workflow_dispatch) and be triggerable by ChatGPT through the available GitHub workflow-dispatch capability/API.

### 5.1 Workflow responsibilities

| Workflow | Responsibility | Expected output |
|---|---|---|
| data-sync.yml | Full refresh of ETF metadata, current universe inputs, and complete available daily K-lines | Validated, accepted data files and sync manifest |
| feature-engineering.yml | Full rebuild of persisted longitudinal and cross-sectional base features | Versioned daily feature files and feature manifest |
| research.yml | Execute a selected research experiment | Research report, tables/chart data, run manifest |
| backtest.yml | Execute a selected strategy/configuration | Equity curve, metrics, holdings, trades, run manifest |
| deploy-pages.yml | Build and deploy static presentation from accepted data and result artifacts | Published Pages site |

Data synchronization and feature engineering are separate workflows/modules so they can be validated and rerun independently. A successful data-sync run should trigger full feature regeneration. Pages deployment should run after publishable data/features/results are committed or otherwise made available.

Research and backtest workflows can be triggered independently against explicitly identified accepted data and feature versions. They must not silently run against a moving or partially updated dataset.

### 5.2 Workflow inputs

Workflows should accept explicit, validated inputs where relevant, such as:

- Experiment ID.
- Strategy ID.
- Date range.
- Optional research/backtest parameters.
- Expected data snapshot or feature-definition version.

Avoid arbitrary shell/code inputs as workflow parameters. The executable code is maintained in the repository and reviewed/versioned through Git.

### 5.3 Run lifecycle and reproducibility

Every run should produce a manifest containing at least:

- Unique run ID.
- Workflow type and run timestamp.
- Git commit SHA used for execution.
- Data snapshot/synchronization ID and effective data cutoff.
- Universe snapshot/version.
- Feature schema/definition version, where applicable.
- Experiment or strategy ID and full parameter set.
- Success/failure status and validation/coverage summary.
- Paths to generated artifacts.

A research/backtest result must be traceable to the exact code, data, feature definitions, and parameters that produced it.

### 5.4 Concurrency and failure handling

- Prevent overlapping full data-sync runs from publishing concurrently.
- Prevent a feature run from consuming data while a new data snapshot is only partially staged.
- Research/backtest runs must pin accepted snapshot identifiers rather than read files being rewritten by another workflow.
- Failed jobs must retain useful logs and failure summaries.
- A failed full sync or feature rebuild must not replace the last accepted dataset/features.
- Use bounded retries for transient source/network failures; do not silently treat a partial fetch as success.

The exact Actions permissions, concurrency groups, artifact retention, and commit/publish strategy will be specified during implementation planning.

## 6. Data architecture

### 6.1 ETF metadata and universe

ETF metadata contains fields required to identify and filter funds, including:

- ETF code and name.
- Tracking underlying/index name and code.
- Latest fund scale.
- Product category/type and fields needed for exception rules.
- Source and synchronization timestamp.

Universe construction order:

1. Fetch and normalize the ETF metadata snapshot.
2. Apply blacklist exclusions.
3. Apply minimum-scale and product-type eligibility rules, including configured exceptions.
4. Group remaining ETFs by normalized tracking-underlying identity.
5. Keep the largest-scale ETF in each group.
6. Persist the current universe snapshot and inclusion/exclusion reason for every candidate.

The V1 baseline is scale >= CNY 300 million, exclusion of bond and short-term bond ETFs, plus explicitly configured special overseas-index exceptions. Exact blacklist entries and exception codes belong in versioned configuration, not scattered hard-coded conditions.

The universe uses the current eligible pool. Research/backtest outputs must disclose survivorship/look-ahead bias; V1 does not reconstruct historical universe membership.

### 6.2 Full data synchronization

V1 uses **full synchronization only**. There is no incremental-sync mode.

Each data-sync run should:

1. Fetch the complete ETF metadata snapshot from the configured source(s).
2. Normalize and validate metadata.
3. Apply blacklist and eligibility rules and build the current ETF universe.
4. Fetch the complete available historical daily K-line history for every ETF in that universe.
5. Normalize and validate every K-line series.
6. Produce a synchronization manifest with source, timestamp, coverage, and validation summary.
7. Publish the new accepted data snapshot only after the entire required dataset passes validation.

Use a staging area for downloaded/transformed files. Do not overwrite accepted data while fetching. If a required ETF or K-line series fails validation or cannot be fetched completely, fail the run and preserve the previous accepted snapshot. The precise policy for provider-confirmed delisted/empty ETFs and recoverable exceptions must be defined in the data-ingestion specification; do not silently omit failed symbols.

Full sync means refetching the complete available history, not merely refreshing the latest trading day. It does not mean that the source can provide history earlier than its actual coverage.

### 6.3 Daily K-line storage

- Keep the complete available daily history for each selected ETF in **one JSON file per ETF**.
- Suggested path: data/market/kline/{etf-code}.json.
- Store trading date, OHLC, volume, and amount.
- Volume unit is shares; amount uses the source's documented currency unit.
- Use forward-adjusted OHLC consistently for features and simulated trades.
- Retain source/provenance and adjustment metadata sufficient to audit refreshes.
- K-line available dates define available trading dates; do not add a separate trading-calendar dependency in V1.

A K-line repository abstraction should hide file layout from feature, research, and backtest modules.

### 6.4 Feature storage and calculation

Persist reusable **daily base features**, including stage returns and other foundational derived fields.

Suggested path: data/features/daily/{etf-code}.json.

Each row represents one ETF on one trading date. It may contain both:

- Longitudinal/base fields computed from that ETF's own K-line history.
- Cross-sectional fields computed by comparing the ETF with the selected universe on that same date.

Feature generation is a two-step process:

1. Calculate longitudinal fields for every ETF/date.
2. For each date, calculate cross-sectional fields across the current eligible universe, then write the resulting daily feature rows back into each ETF's feature file.

This preserves the primary record concept: **one ETF, one date, one feature record**, while supporting both time-series and cross-sectional research.

Standard technical indicators (for example MA, MACD, RSI, Bollinger Bands, ATR) are not stored as a complete precomputed indicator dataset in V1. Calculate them through shared indicator services when research or backtesting needs them. Use the agreed trading-signals library where its definitions match the project's specification; wrap it behind project-owned definitions so library behavior does not silently define product semantics.

Feature definitions must document formula, lookback, warm-up/missing-value behavior, input price basis, and earliest availability date. Persisted feature files and manifests must include schema/definition versions. A successful full data sync is followed by a full feature rebuild for the newly accepted dataset.

## 7. Core code module responsibilities

### Data synchronization and validation

- Fetch ETF metadata and complete available daily K-line histories.
- Normalize provider responses into internal schemas.
- Validate required fields, date uniqueness/order, numeric ranges, missing dates, and suspicious OHLC/volume/amount values.
- Stage all output and publish only after complete validation.
- Record source, fetch time, coverage, validation outcome, and errors.
- Make repeated full runs deterministic where source data is unchanged.

### ETF Universe

- Normalize tracking-underlying identity.
- Apply blacklist and eligibility rules.
- Select the largest eligible ETF per underlying.
- Produce a versioned current-universe snapshot and exclusion reasons.

### Feature Engine

- Own feature definitions and shared calculation functions.
- Generate persisted daily base features.
- Generate cross-sectional fields date by date.
- Provide on-demand technical-indicator calculations.
- Ensure research and backtest use the same implementation.
- Rebuild all persisted features after a successful full data refresh.

### Research

- Select an accepted universe/data snapshot, period, features, and research question.
- Calculate feature distributions, forward-return groupings, correlations, rankings, and rotation statistics.
- Record parameters, versions, sample coverage, and known biases.
- Export reproducible tables, chart data, and Markdown/JSON reports.

### Backtest

- Consume pinned K-lines, universe snapshot, shared features, and strategy code/configuration.
- Run a daily event-driven simulation.
- Keep strategy state isolated and retain per-strategy and portfolio-level results.
- Record orders, fills, holdings, cash, fees, and equity curve.
- Never place real orders.

### Pages presentation

- Read generated, committed result data and report artifacts.
- Present data status, universe, feature summaries, research reports, and backtest results.
- Remain static and read-only.
- Do not run calculations, mutate repository data, dispatch workflows, or accept task configuration.

## 8. Backtest execution contract

The following previously agreed execution assumptions are the V1 baseline and must be carried into the detailed backtest specification:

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

The same-close signal/execution convention is an explicit simulation assumption and must be clearly disclosed in results; it is not a guarantee of real-world fillability.

## 9. End-to-end workflows

### Full data synchronization and feature rebuild

1. ChatGPT or the user dispatches data-sync.yml.
2. The workflow fetches full ETF metadata and builds a candidate current universe.
3. It fetches complete available daily K-lines for all ETFs in that universe into staging.
4. It normalizes and validates the complete staged dataset.
5. If validation succeeds, it publishes the new accepted data snapshot and manifest to the repository; otherwise the prior accepted snapshot remains unchanged.
6. Successful publication triggers feature-engineering.yml.
7. Feature engineering calculates all longitudinal base features, then all cross-sectional features, and publishes a complete versioned feature snapshot.
8. Pages deployment publishes the new data/universe/feature status and summaries.

### Research run

1. User describes a research question to ChatGPT.
2. ChatGPT inspects existing definitions/data and creates or modifies an experiment implementation/configuration in the repository.
3. Changes are committed/reviewed through the GitHub workflow.
4. ChatGPT or the user dispatches research.yml with an experiment ID and explicit parameters.
5. The workflow pins the accepted data/universe/feature versions and executes the experiment.
6. It saves a run manifest, report, tables, and chart data under the research results area.
7. Pages deployment publishes the new report.
8. ChatGPT reads the outputs, interprets findings, and proposes the next experiment.

### Backtest run

1. User describes a strategy hypothesis or requests a strategy change.
2. ChatGPT creates or modifies strategy code/configuration in the repository.
3. Changes are committed/reviewed through the GitHub workflow.
4. ChatGPT or the user dispatches backtest.yml with a strategy ID and explicit parameters.
5. The workflow pins accepted data/universe/feature versions and executes the daily event-driven engine.
6. It saves a run manifest, metrics, equity curve, holdings, trades, and other report artifacts.
7. Pages deployment publishes the new backtest result.
8. ChatGPT interprets the result and iterates on the strategy or research hypothesis.

## 10. Persistence and versioning

No relational database is required in V1. Use repository-managed files and Git history as the primary persistence mechanism.

| Data | V1 storage |
|---|---|
| ETF metadata snapshot | Versioned JSON under data/market/etf/ |
| Blacklist and universe rules | Versioned configuration under config/universe/ |
| Current universe and selection reasons | Versioned JSON under data/universe/ |
| Complete daily K-line history | One JSON file per ETF under data/market/kline/ |
| Persisted daily base features | One JSON file per ETF under data/features/daily/ |
| Technical indicators | Shared on-demand calculation; not persisted as a full dataset |
| Sync/feature/research/backtest manifests | JSON under the corresponding data/results paths |
| Research reports and exports | Markdown/JSON/CSV/chart data under results/research/ |
| Backtest artifacts | JSON/CSV/chart data under results/backtest/ |
| Static presentation source | site/ |
| Published website | GitHub Pages deployment output |

Every generated result must identify the relevant code commit and input data/feature versions. Prefer immutable run-specific result directories; a separate latest pointer/index may identify the newest successful run without destroying historical runs.

Because Git is not an analytical database or large-object store, monitor repository size, Actions runtime, and Pages payload size. Keep generated files deterministic and avoid committing temporary staging files, caches, or redundant copies. A later storage migration can be considered if actual scale requires it.

## 11. Non-functional requirements

- Deterministic results for the same code, accepted data snapshot, feature definitions, and parameters.
- Full data sync and feature generation are safe to rerun.
- Validation failures are visible and do not corrupt the last accepted data/features.
- Research/backtest runs pin immutable input versions.
- Every run retains enough metadata and artifacts to reproduce it.
- Data and calculation versions are traceable.
- No local runtime or always-on server is required for normal use.
- No live-trading credentials or broker integration.
- Pages remains static and read-only.

## 12. Proposed implementation sequence

1. Repository conventions, runtime/toolchain, configuration, and shared run-manifest format.
2. ETF metadata full sync, normalization, validation, blacklist, and universe construction.
3. Full daily K-line sync, staging, validation, and per-ETF JSON publication.
4. Longitudinal base-feature generation and persistence.
5. Cross-sectional feature generation and persistence.
6. Shared on-demand technical-indicator service.
7. Research experiment runner and reproducible report output.
8. Daily event-driven backtest engine using the shared feature layer.
9. Static Pages presentation for data, features, research, and backtest outputs.
10. Actions orchestration, permissions, concurrency, failure recovery, and publication hardening.

Do not create implementation issues until this architecture and the detailed data/feature/backtest specifications have been reviewed and approved.
