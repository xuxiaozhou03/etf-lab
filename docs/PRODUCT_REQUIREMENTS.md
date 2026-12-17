# ETF Quant Research Lab — Product Requirements

> Status: Draft for product review  
> Version: 0.1  
> Scope: Daily-bar quantitative research and historical backtesting for China-listed ETFs.  
> Live trading is explicitly out of scope.

## 1. Product purpose

Build an ETF quantitative research and strategy-validation platform. The system should help answer three questions:

1. **What should be researched?** Build a manageable ETF universe by keeping only the largest eligible ETF for each tracking underlying and excluding blacklisted ETFs.
2. **What can be learned from the data?** Study each ETF through time (longitudinal analysis) and compare ETFs with one another on the same trading date (cross-sectional analysis).
3. **Can a discovered pattern be used?** Turn research hypotheses into strategies and validate them through historical backtests.

The product is not intended to be a quote-watching application or a live-trading system.

## 2. Core product goals

### G1. Build a controlled ETF universe

- Group eligible ETFs by tracking underlying/index.
- Keep only the ETF with the largest latest fund scale in each group.
- Exclude ETFs matching an explicit blacklist.
- Apply the current eligibility baseline: latest fund scale of at least CNY 300 million; exclude bond and short-term bond ETFs by product/name rules; retain explicitly configured special overseas-index exceptions where applicable.
- Make the selection result inspectable: retained ETF, excluded ETF, tracking underlying, scale, and exclusion reason.
- Treat this as a current-universe selection in V1. Historical constituent reconstruction is not required; survivorship/look-ahead bias must be disclosed in research and backtest results.

### G2. Build a reusable K-line feature system

V1 uses daily K-line data only. Valuation data is deferred to a later phase.

The feature system has two complementary dimensions:

- **Longitudinal features:** describe one ETF's own market behavior over time.
- **Cross-sectional features:** compare ETFs in the selected universe on the same trading date.

Both dimensions must be generated from a consistent, reusable feature definition and calculation pipeline.

### G3. Provide research capabilities

The research module should support exploratory analysis and hypothesis validation, including:

- Trend and momentum behavior.
- Volatility and drawdown characteristics.
- Relative strength and cross-sectional ranking.
- ETF rotation and correlation relationships.
- Relationships between historical features and subsequent returns.

Research outputs should include reproducible statistics, charts/tables where appropriate, assumptions, and written conclusions. Research findings are hypotheses until validated; they must not be presented as guaranteed predictive signals.

### G4. Provide historical strategy backtesting

The backtest module should reuse the same feature definitions and calculations as the research module.

V1 should support:

- Single-ETF strategies.
- Multi-ETF selection and rotation strategies.
- Multiple strategies and portfolio-level evaluation, subject to the agreed portfolio rules.

Backtest outputs should include equity curve, returns, drawdown, risk metrics, holdings, orders/trades, and enough detail to reproduce the result.

## 3. V1 scope

### 3.1 ETF universe

- Source ETF metadata and latest fund scale.
- Identify each ETF's tracking underlying consistently.
- Select the largest eligible ETF per tracking underlying.
- Apply the explicit blacklist and eligibility baseline (latest scale >= CNY 300 million; exclude bond and short-term bond ETFs, with configured special overseas-index exceptions).
- Record why each ETF is included or excluded.

The blacklist representation and maintenance process will be specified in the implementation design. The selection policy must be deterministic for a given input snapshot. Apply exclusions before choosing the largest ETF within each tracking-underlying group; choose the largest among the remaining eligible candidates.

### 3.2 Market data

Only the following market data is in scope:

- ETF basic metadata required for universe construction.
- Complete available historical daily K-lines for selected ETFs.

Daily K-line fields:

- Trading date
- Open, high, low, close
- Volume
- Amount/turnover value

Use **forward-adjusted prices consistently** for indicators and simulated trading, as specified by the backtest rules. Preserve source/raw data or sufficient provenance to make transformations auditable.

### 3.3 Feature system

Initial feature families may include:

| Dimension | Feature families |
|---|---|
| Longitudinal | Multi-period returns, moving averages, trend state, momentum, volatility, ATR, Bollinger Bands, drawdown, volume/amount changes |
| Cross-sectional | Same-day return ranks, momentum ranks, volatility ranks, drawdown comparisons, relative strength, cross-sectional breadth |

This list is an initial research toolbox, not a commitment to implement every indicator in the first development increment. Feature definitions must specify lookback window, calculation method, data requirements, missing-value behavior, and availability date.

### 3.4 Research

- Explore distributions and historical behavior of features.
- Compare feature groups and future-return outcomes.
- Study relative strength, rotation, correlation, volatility regimes, and drawdowns.
- Make research periods, sample selection, and assumptions explicit.
- Prevent future data from leaking into a feature or research observation.

### 3.5 Backtesting

Use a daily event-driven backtest. The detailed execution and portfolio rules belong in the technical/backtest specification and must remain consistent with the approved project decisions.

At minimum, the engine must avoid look-ahead in feature availability and order decisions, account for transaction costs, and retain an auditable trade/holding history.

## 4. Explicitly out of scope for V1

- Valuation data and valuation-derived features (PE, PB, PS, historical valuation percentiles).
- Live trading, broker integration, and automatic order placement.
- Intraday data and intraday strategies.
- Individual stock and index constituent market-data pipelines.
- Full dividend, split, and other corporate-action simulation beyond the agreed adjusted-price approach.
- Historical reconstruction of the ETF universe; V1 uses the current eligible universe and documents the resulting bias.

Valuation is a planned later phase and should be added without redesigning the K-line feature pipeline.

## 5. Product principles

1. **Research first:** the platform exists to discover and validate investment hypotheses, not merely display indicators.
2. **One feature definition:** research and backtesting share feature definitions and calculation logic.
3. **Two analytical dimensions:** longitudinal and cross-sectional features are both first-class.
4. **Reproducibility:** data snapshots, parameters, feature definitions, strategy configuration, and backtest assumptions must be traceable.
5. **No hidden bias:** universe survivorship/look-ahead limitations and data availability must be visible.
6. **Incremental scope:** complete the K-line research/backtest loop before introducing valuation data.
7. **No live trading in V1:** all execution is simulated.

## 6. V1 acceptance outcomes

V1 is product-complete when a user can:

1. Build and inspect the eligible ETF universe, including inclusion/exclusion reasons.
2. Load and inspect historical daily K-lines for each selected ETF.
3. Generate longitudinal features for each ETF and cross-sectional features for each date.
4. Run reproducible research analyses over selected periods and ETF samples.
5. Define and run a historical strategy backtest using the shared feature system.
6. Inspect performance, holdings, trades, assumptions, and known limitations.

## 7. Deferred decisions

The following should be resolved in the technical design or implementation planning rather than guessed in this product brief:

- Exact data providers, update cadence, retry, and validation policy.
- Exact blacklist schema and administration workflow.
- Exact initial feature catalogue and formulas.
- Feature storage format and recalculation/invalidation policy.
- Research report format and experiment organization.
- Strategy configuration interface and backtest result storage.
- Detailed execution rules, fees, priority, and portfolio allocation mechanics.

## 8. Delivery sequence

1. Confirm this product scope.
2. Define system architecture and module boundaries.
3. Specify ETF universe and K-line data ingestion/validation/storage.
4. Specify longitudinal and cross-sectional feature definitions.
5. Specify research workflows and reproducible outputs.
6. Specify the backtest engine and execution model.
7. Break the approved design into implementation issues and pull requests.
