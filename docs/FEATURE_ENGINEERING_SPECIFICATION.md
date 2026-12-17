# ETF Quant Research Lab — Feature Engineering Specification

> Status: Draft for review
> Version: 0.1
> Scope: Daily longitudinal and cross-sectional ETF features for research and historical backtesting.
> Related documents: `docs/PRODUCT_REQUIREMENTS.md`, `docs/SYSTEM_ARCHITECTURE.md`, `docs/DATA_SPECIFICATION.md`
> This document defines feature semantics, calculation order, persistence boundaries, versioning, and acceptance criteria. It does not define individual research experiments or strategy rules.

## 1. Purpose and principles

The feature layer converts accepted ETF daily K-lines and the accepted current ETF universe into consistent, reproducible daily observations for research and backtesting.

The feature system has two dimensions:

- **Longitudinal features** describe one ETF's own behavior through time.
- **Cross-sectional features** compare ETFs in the same accepted universe on the same date.

Both dimensions belong to one logical daily feature record. For a given ETF and date, the record may contain longitudinal values and cross-sectional values calculated from the same feature snapshot.

Core principles:

1. One canonical definition and implementation is shared by feature generation, research, and backtesting.
2. Every feature has an explicit formula, input, window, price basis, warm-up behavior, missing-value rule, and availability time.
3. Features use only data available on or before their observation date. No future data may enter a feature value.
4. Longitudinal features are calculated per ETF first; cross-sectional features are calculated across ETFs by date second.
5. Persist compact, reusable base features. Do not persist a large catalogue of technical-indicator time series by default.
6. Every generated feature dataset is tied to exact accepted data, universe, code, and feature-definition versions.
7. A partial or inconsistent dataset must never be presented as a complete feature snapshot.

## 2. Scope and boundaries

### In scope

- Daily features derived from accepted forward-adjusted ETF OHLCV/amount data.
- Longitudinal base features, including daily and multi-period returns, rolling volatility, drawdown, and trading-activity changes.
- Cross-sectional same-date ranks, relative comparisons, and breadth statistics.
- On-demand calculation of technical indicators through shared indicator services.
- Full feature regeneration, validation, versioning, and per-ETF storage.
- Feature availability and missing-data semantics for downstream research/backtesting.

### Out of scope for V1

- Valuation-derived features (PE/PB/PS), index constituents, individual-stock features, and macroeconomic data.
- Intraday features or real-time streaming calculations.
- ML model training, feature selection, automated feature discovery, and feature stores/online serving.
- Historical ETF-universe reconstruction. V1 uses the accepted current universe and discloses survivorship/look-ahead limitations.
- Strategy-specific signals, labels, or future-return targets as input features. Future returns may be produced separately as research labels, never mixed into tradable feature inputs.

## 3. Input data and snapshot contract

The feature workflow reads only accepted, immutable inputs:

- Accepted ETF metadata snapshot.
- Accepted current-universe snapshot and its selection decisions.
- Accepted complete available daily K-line files for the universe.
- Feature definitions and calculation code at the workflow's code commit.

Each run must pin and record:

- `data_commit_sha`: commit containing the accepted metadata, universe, and K-line inputs.
- `universe_snapshot_id` or equivalent manifest reference.
- `feature_definition_version`.
- `feature_code_commit_sha`.
- Run ID, start/end timestamps, and workflow URL/ID.
- Requested scope and per-ETF outcomes.

The workflow must not read uncommitted staging data or silently combine K-lines from different accepted commits. If K-line files were published over multiple commits, the feature run still reads one explicit repository commit representing the complete accepted state at run start.

### 3.1 Canonical price and field semantics

- All OHLC-derived features use the forward-adjusted OHLC from the accepted K-line contract.
- No second adjustment is applied in the feature layer.
- Volume is in shares; amount is normalized to CNY as specified by the data layer.
- The canonical daily return is based on adjusted close.
- Dates are the dates present in each ETF's accepted K-line series. Do not synthesize bars, forward-fill prices, or assume every weekday is a trading day.
- A zero-volume bar remains an observation in the source series. It may support descriptive calculations but indicates that the ETF cannot be traded on that date under the backtest rules.

The feature layer must retain enough provenance to identify the exact input series and price basis.

## 4. Feature record and storage model

### 4.1 Logical grain

The logical grain is:

**one ETF × one trading date × one feature snapshot = one daily feature record.**

A record contains two namespaces:

- `longitudinal`: values derived from that ETF's own history.
- `cross_sectional`: values derived by comparing that ETF with other eligible ETFs on the same date.

A record may contain null values when a feature is not yet computable or its input is unavailable. Missing values must not be replaced with zero unless zero is the mathematically correct value.

### 4.2 Recommended storage layout

Keep one generated feature file per ETF, consistent with the K-line storage convention:

```text
data/
└── features/
    └── daily/
        ├── 510300.json
        ├── 159915.json
        └── ...
results/
└── manifests/
    └── feature-engineering/
        └── <run-id>.json
```

Each ETF file contains the complete generated daily feature history for that ETF in the feature snapshot. The files are published as one complete feature snapshot, not independently accepted as a new cross-sectional dataset.

The run manifest identifies the exact commit and file set. Git history preserves prior feature snapshots. Do not duplicate the same dataset into timestamped directories solely for versioning.

### 4.3 Illustrative file shape

Field names below are illustrative but establish the intended separation and grain:

```json
{
  "schema_version": 1,
  "feature_definition_version": "1.0.0",
  "etf_code": "510300",
  "data_commit_sha": "<accepted-data-commit>",
  "universe_snapshot_id": "<universe-snapshot>",
  "price_basis": "forward_adjusted",
  "records": [
    {
      "date": "2026-12-17",
      "longitudinal": {
        "return_1d": 0.012,
        "return_5d": 0.034,
        "return_20d": -0.018,
        "volatility_20d": 0.016,
        "drawdown_60d": -0.042
      },
      "cross_sectional": {
        "return_20d_rank": 0.82,
        "return_20d_percentile": 0.82,
        "volatility_20d_percentile": 0.31
      }
    }
  ]
}
```

The example is not real market data. The manifest, not duplicated per-record metadata, is the authoritative source for run-level provenance.

## 5. Calculation pipeline

The required order is:

1. Load and validate the pinned accepted metadata, universe, and K-line snapshot.
2. Build the calculation date set from the union of dates present in accepted K-line files.
3. Calculate longitudinal features independently for each ETF in ascending date order.
4. Validate longitudinal outputs and retain each ETF/date result in memory or temporary staging.
5. For each date, assemble the cross-section from eligible ETFs with valid inputs for the relevant feature.
6. Calculate cross-sectional ranks, percentiles, relative values, and breadth statistics.
7. Merge cross-sectional values into the matching ETF/date longitudinal records.
8. Validate record grain, feature ranges, cross-sectional consistency, and coverage.
9. Publish all ETF feature files and the feature manifest as one complete feature snapshot.
10. Publish status and summaries to Pages.

Longitudinal calculations must not depend on cross-sectional outputs. Cross-sectional calculations may depend on longitudinal values from the same date, but not on future dates.

### 5.1 Date alignment

- Use actual K-line dates for each ETF; do not create missing rows for dates on which that ETF has no bar.
- For a cross-sectional calculation on date D, include only ETFs that belong to the pinned universe and have a valid required input on D.
- Do not carry a prior date's value forward to fill a missing observation.
- Record the number of eligible members and valid observations used for each cross-sectional statistic.
- A rank based on a small or materially incomplete cross-section must be marked unavailable or flagged according to a documented minimum-sample rule; do not silently rank a tiny subset as if it were the full universe.
- Cross-sectional outputs are scoped to the pinned universe snapshot. A change in universe membership creates a different feature snapshot even if some individual ETF values are unchanged.

### 5.2 Warm-up and earliest availability

Rolling features require sufficient prior observations. Before the required history exists, the value is null and the record may still be emitted.

For a window of N observations, the default is to require N valid observations unless the individual definition explicitly specifies another rule. No partial-window estimate is silently substituted for a full-window result.

Every feature definition must state its minimum observation count and earliest available date rule. Different ETFs may therefore have different first valid feature dates.

## 6. V1 persisted base feature catalogue

The persisted catalogue should remain compact and focus on reusable descriptive facts. Exact windows are centralized in configuration/definitions and versioned; consumers must not invent alternate meanings for the same feature name.

### 6.1 Longitudinal base features

| Feature family | Initial features | Definition |
|---|---|---|
| Daily return | `return_1d` | Adjusted close percentage change versus the previous available K-line observation |
| Multi-period return | `return_5d`, `return_20d`, `return_60d`, `return_120d` | Adjusted close percentage change over N observations; `close[t] / close[t-N] - 1` |
| Rolling volatility | `volatility_20d`, `volatility_60d` | Sample standard deviation of daily close-to-close returns over the trailing N observations; annualized value may be added as a separately named feature |
| Rolling drawdown | `drawdown_20d`, `drawdown_60d` | Current adjusted close relative to the maximum adjusted close in the trailing N-observation window, minus one |
| Activity change | `volume_change_1d`, `amount_change_1d` | Percentage change versus previous available observation, null when the prior value is zero or unavailable |
| Activity relative level | `volume_ratio_20d`, `amount_ratio_20d` | Current value divided by the mean of the prior N observations; definition must state whether current day is excluded |

Rules:

- N means N observations in that ETF's own available daily series, not N calendar days.
- For multi-period return, N means the close N observations before the current observation; it therefore requires N+1 closes.
- Volatility uses daily returns ending on the current date and a trailing window of N daily returns. The standard-deviation convention (sample or population) is part of the versioned definition; V1 default is sample standard deviation.
- Rolling drawdown compares current close with the maximum close in the trailing window including the current date.
- Activity ratios compare the current observation with the trailing baseline excluding the current date, so the current observation does not inflate its own baseline.
- If amount is null, amount-derived features are null. Do not substitute volume × close as a hidden proxy.
- If the previous activity value or baseline is zero, the ratio/change is null rather than infinity.

This is the initial persisted baseline, not a requirement to persist every possible period. Additional features require a named definition and a reason they are useful across multiple research questions.

### 6.2 Cross-sectional base features

Calculate cross-sectional values independently for each date and each source feature:

| Feature family | Initial features | Definition |
|---|---|---|
| Return rank | `return_1d_rank`, `return_20d_rank`, `return_60d_rank` | Rank ETFs by the corresponding same-date longitudinal return |
| Momentum rank | `return_120d_rank` | Rank ETFs by same-date 120-observation return |
| Volatility rank | `volatility_20d_rank`, `volatility_60d_rank` | Rank ETFs by same-date rolling volatility |
| Drawdown rank | `drawdown_60d_rank` | Rank ETFs by same-date drawdown |
| Relative strength | `relative_return_20d`, `relative_return_60d` | ETF return minus the same-date cross-sectional mean return |
| Breadth | `breadth_positive_20d`, `breadth_positive_60d` | Fraction of eligible ETFs with a positive corresponding return on that date |

Rank conventions:

- Persist a normalized percentile in [0, 1], where 1 means strongest/highest value within that date's valid cross-section.
- Use average rank for ties, then normalize consistently using the number of valid observations. The exact normalization formula must be fixed in the feature definition and tested.
- The word `rank` refers to this normalized percentile, not an integer ordinal rank.
- Higher return is stronger; higher volatility means more volatile; drawdown is ordered numerically (less negative is higher).
- Persist the valid cross-section count for each date/feature family in the manifest or shared date-level summary so users can assess rank reliability.
- Breadth denominator is the number of eligible ETFs with a valid return for that feature on that date, not the total universe size when observations are missing.

Cross-sectional values are descriptive of the current selected universe. They are not historical-universe-neutral market breadth measures.

## 7. Technical indicators: shared on-demand calculation

Standard technical indicators are not part of the default persisted daily feature files. They are calculated on demand by the shared indicator service when a research experiment or strategy requests them.

Initial supported families may include:

- Moving averages and moving-average relationships.
- MACD.
- RSI.
- Bollinger Bands.
- ATR.
- Other indicators added through explicit definitions.

The project may use `trading-signals` as a low-level calculation library. It is an implementation dependency, not the source of product semantics.

The project-owned indicator layer must define:

- Stable feature/indicator name and parameters.
- Input fields and price basis.
- Window/period conventions.
- Whether the current bar is included.
- Warm-up and null behavior.
- Output units and interpretation.
- Definition/version identifier.

Research and backtesting must call the same project-owned indicator service. They must not call the library independently with inconsistent defaults or implement duplicate formulas.

On-demand means calculated from the pinned K-line series when requested. It does not mean calculation from live market data, and it does not permit access to future observations. Caching may be introduced as an internal performance optimization only if the cache key includes the data snapshot, definition, parameters, and code version; cache contents are not a new authoritative dataset.

## 8. Feature definitions and versioning

Every feature must have a machine-readable or otherwise centrally maintained definition containing at least:

- Stable feature ID/name.
- Dimension: longitudinal or cross-sectional.
- Description and formula.
- Input feature/fields.
- Window and observation convention.
- Price basis and units, where relevant.
- Current-observation inclusion/exclusion rule.
- Minimum history/warm-up requirement.
- Missing-value and zero-denominator behavior.
- Earliest availability rule.
- Output type and expected range, if bounded.
- Definition version and status (active/deprecated).

Versioning rules:

- A change to formula, window semantics, price basis, ranking convention, missing-value behavior, or availability rule is a semantic change and requires a feature-definition version change.
- A bug fix that changes historical values also requires a new version and full regeneration.
- A purely internal performance refactor that preserves all outputs does not require a semantic version change, but code commit SHA is still recorded.
- Do not silently overwrite historical research/backtest provenance. Each run records the exact feature-definition version and input commit.
- Deprecated features remain readable for old result interpretation; new experiments should use active definitions.

The initial catalogue is versioned as a coherent feature-definition set. Avoid independently versioning every field unless there is a concrete compatibility need.

## 9. Missing data, quality, and validation

### 9.1 Missing values

- Null means not computable or unavailable; zero means a valid numeric zero.
- Never forward-fill prices, returns, indicators, or cross-sectional values.
- Insufficient lookback produces null.
- Missing amount propagates to amount-derived features as null.
- Zero denominator produces null for ratios and percentage changes.
- An ETF with a valid K-line but insufficient history remains in the feature dataset with null warm-up values.
- An ETF selected in the universe but missing its required accepted K-line series prevents a complete feature snapshot.

### 9.2 Validation

Hard errors that prevent publishing the complete feature snapshot:

- Duplicate ETF/date records.
- Duplicate or unsorted dates within an ETF file.
- A feature record references an ETF outside the pinned universe.
- A feature record date does not correspond to that ETF's accepted K-line date.
- Non-finite numeric outputs.
- Output schema or definition version mismatch.
- A required universe ETF is missing from the generated output.
- Cross-sectional records for the same date were calculated from inconsistent universe/data snapshots.
- A feature value uses future observations or violates its declared availability rule.

Warnings to record and inspect:

- Unexpectedly high null rate after warm-up.
- Large changes in feature distributions versus the prior accepted snapshot.
- Very small valid cross-section counts.
- Extreme but mathematically valid values.
- Materially changed historical features caused by revised adjusted K-lines.

Validation must not clip or silently rewrite unusual but valid values.

## 10. Full regeneration and publication

V1 uses full feature regeneration rather than incremental feature updates.

Reasons:

- K-line synchronization fetches complete available histories.
- Forward-adjusted historical prices may be revised by the provider.
- Cross-sectional features depend on the complete same-date universe.
- Full regeneration is simpler to reproduce and validate at the current project scale.

Workflow behavior:

1. Trigger manually or after an accepted data publication.
2. Pin the accepted input commit and feature code/definition version.
3. Calculate all longitudinal features for all universe ETFs.
4. Calculate cross-sectional features for all dates.
5. Validate the complete output set.
6. Publish all per-ETF files and the run manifest in one feature-snapshot commit.
7. If any required ETF fails or any hard validation error occurs, do not replace the previous accepted feature snapshot.
8. Keep failure logs/manifest as workflow artifacts and report the failed ETF/stage.
9. Publish the new feature status to Pages only after successful publication.

Feature publication is all-or-nothing across the feature snapshot, even though K-line synchronization is published per ETF. This prevents cross-sectional files from representing mixed calculation states.

A partial K-line dataset may be useful for diagnosis, but it must not produce a feature snapshot labelled complete for the current universe. If a future workflow explicitly supports partial research, it must label the scope and cannot be confused with the complete current-universe feature snapshot.

## 11. Consumption contract for research and backtesting

- Research and backtesting consume persisted base features and shared on-demand indicator services.
- Both use the same feature definitions, parameter semantics, and calculation code.
- Consumers must pin the feature snapshot and its underlying data/universe references.
- Consumers must not independently recompute persisted base features under the same feature IDs.
- Strategy-specific transformations may be implemented in strategy code, but must not redefine a common feature.
- Future-return labels and outcome metrics belong to research evaluation/backtest outputs, not to tradable input features.
- A feature is available to a same-day close-based simulation only after the required daily bar is available. The agreed V1 backtest convention generates a signal and simulates execution at the same T-day close; this is a simulation assumption and must remain disclosed. Feature code must not accidentally use any T+1 or later information.

## 12. Run manifest and observability

Each feature run manifest should include:

- Run ID, status, timestamps, workflow URL/ID.
- Feature code commit SHA.
- Feature-definition version.
- Accepted data commit SHA.
- Metadata and universe snapshot identifiers.
- Price basis.
- Requested universe and ETF count.
- Successful/failed ETF counts and error details.
- Per-ETF record counts and first/last feature dates.
- Feature catalogue and schema versions.
- Null-rate/coverage summaries for important features.
- Cross-sectional valid-member counts by date (or a compact reference to a date-level summary).
- Validation errors and warnings.
- Published feature commit SHA, when successful.

The Pages presentation should expose the latest feature run status, feature-definition version, input snapshot, coverage, and selected feature summaries. Pages does not calculate features.

## 13. Acceptance criteria

The feature layer is acceptable when:

1. A manually dispatched GitHub Action can regenerate features from one pinned accepted data/universe snapshot.
2. Longitudinal features are calculated per ETF before cross-sectional calculations.
3. Each ETF/date has at most one logical daily feature record containing both feature dimensions.
4. The initial persisted base catalogue is implemented with documented formulas, windows, warm-up, and null behavior.
5. Cross-sectional ranks and breadth use same-date members of the pinned universe only.
6. No future data, forward-fill, or synthetic bars enter feature calculations.
7. Technical indicators are available through a shared on-demand service and are not independently implemented by research/backtest.
8. Feature outputs are versioned and reproducible from recorded code, definitions, and data snapshots.
9. All ETF files are published as one complete feature snapshot; failed runs preserve the prior accepted snapshot.
10. Research and backtest can consume the same persisted features and shared indicator service.
11. Pages can display feature run status and summaries without performing quantitative calculations.

## 14. Decisions requested for review

The proposed V1 defaults are:

1. **Logical record:** one ETF × one date, with `longitudinal` and `cross_sectional` namespaces in the same record.
2. **Storage:** one complete daily feature JSON file per ETF, plus a run manifest.
3. **Persisted features:** compact base features (returns, rolling volatility, drawdown, activity changes/ratios, cross-sectional ranks/relative strength/breadth).
4. **Technical indicators:** calculate on demand through one shared project-owned service; use `trading-signals` only as an underlying library if appropriate.
5. **Calculation order:** longitudinal first, then cross-sectional by date, then merge into each ETF/date record.
6. **Publication:** full regeneration and all-or-nothing publication for the feature snapshot.
7. **Missing values:** null for insufficient history/unavailable input; no forward-fill or synthetic data.
8. **Versioning:** one coherent feature-definition version plus code commit and input snapshot references.

Please review these defaults and the initial catalogue. Exact catalogue additions, window choices, rank normalization, and any minimum cross-section threshold can be finalized in implementation only after their semantics are explicitly documented.

Once approved, the next design document should be the **Research Specification**, defining how ChatGPT turns a research question into reproducible experiments, how Actions execute them, and how findings/reports are stored and evaluated.
