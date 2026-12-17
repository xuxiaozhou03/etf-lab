# ETF Quant Research Lab — Product Requirements

> Status: Approved — revised for GitHub-native execution
> Version: 0.2
> Scope: Daily-bar quantitative research and historical backtesting for China-listed ETFs.
> Live trading is explicitly out of scope.

## 1. Product purpose

Build an ETF quantitative research and strategy-validation platform. It should help answer three questions:

1. **What should be researched?** Build a manageable ETF universe by keeping only the largest eligible ETF for each tracking underlying and excluding blacklisted ETFs.
2. **What can be learned from the data?** Study each ETF through time (longitudinal analysis) and compare ETFs with one another on the same trading date (cross-sectional analysis).
3. **Can a discovered pattern be used?** Turn research hypotheses into strategies and validate them through historical backtests.

The product is not a quote-watching application, an online calculation service, or a live-trading system. Its primary workflow is operated through the web version of ChatGPT and GitHub.

## 2. Core operating model

The product uses a GitHub-native workflow:

- **ChatGPT (web):** The primary research and development entry point. It helps formulate research plans, writes or modifies research/strategy/system code, reviews outputs, and triggers GitHub Actions through GitHub integration/API capabilities.
- **GitHub repository:** The source of truth for code, configuration, ETF metadata snapshots, K-line data, persisted features, and reproducible research/backtest outputs.
- **GitHub Actions:** The cloud execution environment for data synchronization, feature engineering, research experiments, backtests, validation, and publishing.
- **GitHub Pages:** A static, read-only presentation site for data status, feature summaries, research reports, and backtest results.

Pages is for viewing results only. It does not provide forms or controls to start, edit, or configure tasks. All task creation, code/configuration changes, and execution are performed through ChatGPT/GitHub and triggered through GitHub Actions.

No local runtime is required for the normal product workflow. No always-on API server, database service, or local worker is required in V1.

## 3. Core product goals

### G1. Build a controlled ETF universe

- Group eligible ETFs by tracking underlying/index.
- Keep only the ETF with the largest latest fund scale in each group.
- Exclude ETFs matching an explicit blacklist.
- Apply the current eligibility baseline: latest fund scale of at least CNY 300 million; exclude bond and short-term bond ETFs by product/name rules; retain explicitly configured special overseas-index exceptions where applicable.
- Make the selection result inspectable: retained ETF, excluded ETF, tracking underlying, scale, and exclusion reason.
- Treat this as a current-universe selection in V1. Historical constituent reconstruction is not required; survivorship/look-ahead bias must be disclosed in research and backtest results.

### G2. Maintain a reproducible K-line data foundation

V1 uses ETF basic metadata and complete available historical daily K-lines. Data is synchronized by a full-refresh GitHub Actions workflow and committed/versioned in the repository.

- Each data-sync run fetches the ETF metadata snapshot and the complete available daily K-line history required by the current eligible ETF universe.
- V1 uses full synchronization only; incremental synchronization is not part of the design.
- Data must be staged and validated before replacing the currently accepted dataset. A failed or incomplete run must not publish a partially refreshed dataset.
- Data source, synchronization time, validation outcome, and relevant adjustment/provenance information must be retained.

Valuation data is deferred to a later phase.

### G3. Build a reusable feature-engineering system

The feature system has two complementary dimensions:

- **Longitudinal features:** describe one ETF's own market behavior over time.
- **Cross-sectional features:** compare ETFs in the selected universe on the same trading date.

Both dimensions must use consistent, versioned definitions and a shared calculation pipeline. Feature engineering is a distinct stage between data preparation and research/backtesting. Research and backtesting must not implement their own competing feature calculations.

### G4. Provide research capabilities

The research module should support exploratory analysis and hypothesis validation, including:

- Trend and momentum behavior.
- Volatility and drawdown characteristics.
- Relative strength and cross-sectional ranking.
- ETF rotation and correlation relationships.
- Relationships between historical features and subsequent returns.

ChatGPT develops or adjusts experiment code/configuration; GitHub Actions executes it. Research outputs include reproducible statistics, charts/tables where appropriate, assumptions, and written conclusions. Findings are hypotheses until validated; they must not be presented as guaranteed predictive signals.

### G5. Provide historical strategy backtesting

The backtest module reuses the same feature definitions and calculations as the research module.

V1 should support:

- Single-ETF strategies.
- Multi-ETF selection and rotation strategies.
- Multiple strategies and portfolio-level evaluation, subject to the agreed portfolio rules.

ChatGPT develops or adjusts strategy code/configuration; GitHub Actions executes it. Backtest outputs include equity curve, returns, drawdown, risk metrics, holdings, orders/trades, and enough detail to reproduce the result.

## 4. V1 scope

### 4.1 ETF universe

- Synchronize ETF metadata and latest fund scale.
- Identify each ETF's tracking underlying/index consistently.
- Apply blacklist and eligibility rules before grouping.
- Select the largest eligible ETF per tracking underlying.
- Record why each ETF is included or excluded.

The current eligibility baseline is scale >= CNY 300 million, excluding bond and short-term bond ETFs, with configured special overseas-index exceptions. The selection policy must be deterministic for a given input snapshot.

### 4.2 Market data

Only the following market data is in scope:

- ETF basic metadata required for universe construction.
- Complete available historical daily K-lines for the selected ETFs.

Daily K-line fields:

- Trading date
- Open, high, low, close
- Volume
- Amount/turnover value

Use **forward-adjusted prices consistently** for indicators and simulated trading, as specified by the backtest rules. Preserve source/raw data or sufficient provenance to make transformations auditable.

### 4.3 Feature system

Initial feature families may include:

| Dimension | Feature families |
|---|---|
| Longitudinal | Multi-period returns, moving averages, trend state, momentum, volatility, ATR, Bollinger Bands, drawdown, volume/amount changes |
| Cross-sectional | Same-day return ranks, momentum ranks, volatility ranks, drawdown comparisons, relative strength, cross-sectional breadth |

This is an initial research toolbox, not a commitment to implement every indicator in the first development increment. Feature definitions must specify lookback window, calculation method, data requirements, missing-value behavior, input price basis, and availability date.

Persisted daily base features are generated by the feature-engineering workflow. Standard technical indicators may be calculated on demand by the shared feature/indicator code when a research or strategy requires them; they must not be independently reimplemented by each consumer.

### 4.4 Research and backtesting

- Research runs are reproducible and record code version, data snapshot/version, feature-definition version, parameters, sample coverage, and assumptions.
- Backtests use the same shared feature layer and record strategy version, parameters, data snapshot/version, execution assumptions, and results.
- Both are executed by GitHub Actions, not by Pages or a user-facing server.
- Result artifacts are retained in the repository and published to Pages for viewing.

## 5. Task execution and publishing

V1 exposes GitHub Actions workflows for the main task types:

| Workflow | Responsibility | Trigger |
|---|---|---|
| Data synchronization | Full refresh of ETF metadata and selected ETF daily K-lines; validate and publish accepted data | Manual dispatch / ChatGPT-triggered |
| Feature engineering | Rebuild the current universe's persisted longitudinal and cross-sectional base features | Manual dispatch / ChatGPT-triggered; after successful data sync |
| Research | Execute a selected research experiment and save reproducible outputs | Manual dispatch / ChatGPT-triggered |
| Backtest | Execute a selected strategy/configuration and save reproducible outputs | Manual dispatch / ChatGPT-triggered |
| Pages publishing | Build/deploy the static result presentation site | Automatically after publishable data/results change; may also support manual dispatch |

A successful full data synchronization should lead to full feature regeneration. Research and backtest runs can be triggered independently against an explicitly identified accepted data/feature snapshot; they do not need to synchronize data on every run.

ChatGPT may modify code or experiment/strategy configuration through the repository workflow, then trigger the corresponding Action. Pages remains read-only.

## 6. GitHub Pages presentation

Pages is a static presentation layer only. It should provide a clear way to browse:

- Latest data synchronization status and ETF universe.
- Data coverage and validation summaries.
- Feature definitions/version and selected feature summaries.
- Research experiment history and reports.
- Backtest run history, performance metrics, equity curves, drawdowns, holdings, and trades.

Pages must not execute quantitative calculations, host a task queue, or provide task-submission/configuration controls. All new tasks and changes are made through ChatGPT/GitHub and run by Actions.

## 7. Explicitly out of scope for V1

- Valuation data and valuation-derived features (PE, PB, PS, historical valuation percentiles).
- Live trading, broker integration, and automatic order placement.
- Intraday data and intraday strategies.
- Individual stock and index constituent market-data pipelines.
- Full dividend, split, and other corporate-action simulation beyond the agreed adjusted-price approach.
- Historical reconstruction of the ETF universe; V1 uses the current eligible universe and documents the resulting bias.
- An always-on backend/API service, server-side database, or local worker.
- A Pages-based interactive task console.
- Incremental data synchronization.

Valuation is a planned later phase and should be added without redesigning the K-line feature pipeline.

## 8. Product principles

1. **Research first:** the platform exists to discover and validate investment hypotheses, not merely display indicators.
2. **ChatGPT-driven workflow:** ChatGPT is the primary interface for research planning and code/configuration changes.
3. **GitHub-native execution:** GitHub Actions is the execution environment; Pages is the read-only result surface.
4. **One feature definition:** research and backtesting share feature definitions and calculation logic.
5. **Two analytical dimensions:** longitudinal and cross-sectional features are both first-class.
6. **Reproducibility:** data snapshots, code versions, parameters, feature definitions, strategy configuration, and backtest assumptions must be traceable.
7. **Safe full refresh:** new data is validated before replacing accepted repository data.
8. **No hidden bias:** universe survivorship/look-ahead limitations and data availability must be visible.
9. **No live trading in V1:** all execution is simulated.

## 9. V1 acceptance outcomes

V1 is product-complete when:

1. A GitHub Action can fully synchronize ETF metadata and complete available daily K-lines for the current eligible universe.
2. Invalid or incomplete synchronization cannot partially replace the accepted dataset.
3. The ETF universe can be built and inspected, including inclusion/exclusion reasons.
4. A GitHub Action can fully regenerate longitudinal and cross-sectional daily base features.
5. ChatGPT can create/update research experiment code/configuration and trigger Actions to execute it.
6. ChatGPT can create/update strategy code/configuration and trigger Actions to execute historical backtests.
7. Research and backtest runs retain enough metadata and artifacts to reproduce and inspect them.
8. GitHub Pages presents the latest data, feature, research, and backtest results as a static read-only site.
9. The normal workflow does not require the user to run the project locally or maintain a server.

## 10. Deferred decisions

The following should be resolved in technical specifications or implementation planning:

- Exact data providers and source-specific full-history endpoints.
- Exact blacklist schema and maintenance workflow.
- Detailed full-refresh staging, validation, and atomic publication mechanism.
- Exact initial feature catalogue and formulas.
- Feature storage format and schema/version policy.
- Research experiment organization and report format.
- Strategy code/configuration conventions and backtest result schema.
- GitHub Actions permissions, concurrency, artifact retention, and repository commit strategy.
- Pages information architecture and charting implementation.
- Detailed backtest execution rules, fees, priority, and portfolio allocation mechanics.

## 11. Delivery sequence

1. Confirm this product scope and GitHub-native operating model.
2. Approve the system architecture.
3. Specify ETF metadata/K-line full synchronization, validation, and storage.
4. Specify ETF universe and feature definitions/storage/regeneration.
5. Specify research experiment execution and result artifacts.
6. Specify the backtest engine, strategy interface, and execution model.
7. Specify Pages result presentation and Actions orchestration.
8. Break the approved design into implementation issues and pull requests.
