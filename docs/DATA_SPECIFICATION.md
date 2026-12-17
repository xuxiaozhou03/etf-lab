# ETF Quant Research Lab — Data Specification

> Status: Draft for review
> Version: 0.2
> Scope: ETF metadata, current-universe construction inputs, and complete available daily K-line synchronization/storage.
> Related documents: `docs/PRODUCT_REQUIREMENTS.md`, `docs/SYSTEM_ARCHITECTURE.md`
> This document defines data contracts and operational guarantees. It does not select a final provider or define implementation tasks.

## 1. Purpose and boundaries

This specification defines how V1 acquires, normalizes, validates, publishes, and stores the data used by feature engineering, research, and backtesting.

In scope:

- ETF product metadata and latest fund scale required to construct the current ETF universe.
- Blacklist/eligibility inputs and the resulting current-universe snapshot.
- Complete available historical daily K-lines for every ETF selected into that universe.
- Full-refresh execution, validation, failure recovery, provenance, and reproducibility.

Out of scope:

- Valuation data (PE/PB/PS), index constituents, individual-stock data, intraday data, and historical ETF-universe reconstruction.
- Incremental synchronization.
- Live quotes or trading.
- A permanent database or always-on data service.

V1 provider: **Hongsehuojian (红色火箭, hongsehuojian.com)** for both ETF metadata and daily K-lines. Provider-specific acquisition must sit behind a replaceable adapter and must not leak provider response formats into downstream modules. The provider is selected for V1, but its endpoint behavior, historical coverage, adjustment semantics, units, completeness, and automated-access constraints remain subject to hands-on verification before production synchronization.

## 2. Confirmed product decisions

The following are treated as established requirements, not open questions:

1. Synchronization is initiated manually through GitHub Actions (including ChatGPT-triggered dispatch).
2. Every synchronization is a full refresh: fetch the complete history currently available from the provider, not only recent bars.
3. ETF metadata is refreshed as a complete snapshot; the eligible universe is rebuilt from that snapshot.
4. K-lines are fetched for every ETF in the newly constructed current universe.
5. New data is staged and validated before publication. A failed or incomplete required refresh must leave the last accepted dataset untouched.
6. Accepted data is stored in the Git repository and versioned by Git history.
7. Store one complete daily K-line JSON file per ETF.
8. K-line volume is expressed in shares. Amount uses the provider's documented currency unit and must be normalized consistently.
9. Forward-adjusted OHLC is the common price basis for features and simulated trading.
10. K-line available dates define the usable trading dates; V1 does not introduce a separate trading-calendar dependency.
11. The current ETF universe is used, with survivorship/look-ahead limitations disclosed. Historical universe membership is not reconstructed.
12. A successful data publication triggers full feature regeneration.
13. V1 uses Hongsehuojian (红色火箭, `hongsehuojian.com`) as the single supplier for ETF metadata and daily K-lines.

## 3. Data flow

```text
Manual Action dispatch
        |
        v
Fetch complete ETF metadata snapshot
        |
        v
Normalize + validate metadata
        |
        v
Apply blacklist and eligibility rules
        |
        v
Build candidate current ETF universe
        |
        v
Fetch complete available daily K-lines for every selected ETF
        |
        v
Normalize + validate all K-line series
        |
        v
Cross-dataset completeness and consistency checks
        |
        v
Write sync manifest + staged dataset
        |
        v
Publish accepted dataset in one Git commit
        |
        v
Trigger full feature regeneration
        |
        v
Publish data status to Pages
```

No downstream feature, research, or backtest job may read a staging directory. Consumers use only the latest accepted dataset or an explicitly pinned accepted commit.

## 4. Provider abstraction

### 4.1 Design principle

Implement provider adapters behind project-owned interfaces. A provider adapter is responsible for network access, pagination/rate limits, provider-specific field mapping, and source-specific completeness evidence. It must return normalized domain records to the ingestion pipeline.

The rest of the system must not depend on provider SDK types, provider-specific field names, or provider-specific date/number encodings.

### 4.2 Logical provider capabilities

The V1 ingestion layer needs these capabilities:

| Capability | Required output |
|---|---|
| ETF metadata snapshot | Complete candidate ETF list and fields needed for identity, type, scale, and eligibility |
| Daily K-line history | Complete available daily series for one ETF, including adjusted OHLC and volume/amount |
| Source metadata | Provider identifier, retrieval timestamp, coverage, adjustment mode, units, and completeness evidence |

V1 uses one provider for both metadata and K-lines: Hongsehuojian. The adapter boundary remains provider-neutral so another source can be introduced later. If a future version splits metadata and K-lines across providers, each dataset must retain its own provenance and cross-provider identifiers must be mapped through the normalized ETF code.

### 4.3 Adapter contract (logical)

The exact language-level interface is an implementation detail, but the adapter must support equivalent operations:

- Fetch a complete ETF metadata snapshot.
- Fetch the complete available daily K-line history for a specified ETF and adjustment mode.
- Return source metadata and explicit errors.
- Distinguish a confirmed empty/no-history response from timeout, rate limit, access denial, malformed response, and unknown failure.
- Report whether pagination or other provider limits were fully exhausted.

A response must never be treated as complete merely because the request returned HTTP success.

### 4.4 Provider selection criteria

Provider evaluation should consider:

- Coverage of China-listed ETFs and historical depth.
- Availability and semantics of forward-adjusted OHLC.
- Reliability and repeatability of full-history retrieval.
- Metadata quality, especially tracking index identity and fund scale.
- Rate limits, anti-bot restrictions, and operational stability in GitHub Actions.
- Licensing/terms and whether automated retrieval and repository publication are permitted.
- Ability to detect incomplete pagination or partial history.
- Cost and dependence on credentials/cookies.

Hongsehuojian is approved as the intended V1 provider. Provider suitability is still an implementation acceptance gate: the first hands-on evaluation must verify coverage, adjustment semantics, units, completeness, operational stability, and applicable usage terms before a full-universe sync is accepted.

### 4.5 V1 Hongsehuojian integration

- Provider identifier: `hongsehuojian`.
- Website: `https://www.hongsehuojian.com/`.
- ETF metadata: use the site's ETF-list capability previously identified as `findListByEtf`; the exact request URL, parameters, pagination behavior, response fields, and scale units must be captured in a provider contract fixture during implementation.
- Daily K-lines: use Hongsehuojian's ETF historical daily K-line capability. The exact endpoint and its supported adjustment modes, date-range behavior, pagination/record limits, volume unit, and amount unit are not yet verified by the public page inspection. Do not guess an endpoint or assume forward-adjusted output.
- Before implementing full-universe sync, run a provider probe against a small representative ETF sample. Capture sanitized request/response fixtures and verify: metadata completeness; scale and tracking-index fields; earliest/latest K-line dates; total history; forward-adjustment semantics; volume/amount units; and behavior for empty, invalid, and throttled requests.
- If Hongsehuojian cannot provide forward-adjusted OHLC directly, determine whether its documented raw-price/adjustment-factor data can be transformed reliably. Do not silently substitute raw or backward-adjusted prices.
- Record endpoint identifiers and provider contract/fixture version in every data-sync manifest. Keep all endpoint-specific logic inside the Hongsehuojian adapter.

## 5. Normalized data contracts

All normalized records must use stable project-owned field names. Raw provider payloads must not be consumed directly by feature/research/backtest code.

### 5.1 ETF metadata record

One record represents one ETF product in one metadata snapshot.

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `code` | string | Yes | Canonical ETF code; preserve leading zeros |
| `name` | string | Yes | Product name as reported by source |
| `tracking_index_code` | string or null | Conditional | Canonical tracking index/underlying code |
| `tracking_index_name` | string or null | Conditional | Tracking index/underlying name |
| `fund_scale_yuan` | number or null | Yes* | Latest known fund scale, normalized to CNY |
| `product_type` | string | Yes | Normalized type used by eligibility rules |
| `listing_date` | date or null | No | Listing date, if reliably available |
| `source` | object | Yes | Provider and retrieval provenance |

`Yes*` means the field must be present in the normalized schema, but may be null only when the product is excluded with an explicit reason or when a documented exception applies. A missing scale must never silently pass the minimum-scale rule.

Additional provider fields may be retained in a raw/source-specific area when they are useful for audit, but downstream code should depend only on the normalized contract.

Identity rules:

- ETF code is a string, never a number.
- Normalize exchange suffixes/case/whitespace at the provider boundary.
- Do not infer tracking index identity from ETF name when a reliable code/field exists.
- If tracking identity is missing or ambiguous, mark the record unresolved and exclude it from automatic grouping until reviewed; do not merge unrelated ETFs based on fuzzy name matching.

### 5.2 Daily K-line record

One record represents one ETF on one trading date.

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `date` | `YYYY-MM-DD` string | Yes | Trading date |
| `open` | number | Yes | Forward-adjusted open |
| `high` | number | Yes | Forward-adjusted high |
| `low` | number | Yes | Forward-adjusted low |
| `close` | number | Yes | Forward-adjusted close |
| `volume` | number | Yes | Trading volume in shares |
| `amount` | number or null | Yes | Turnover amount in normalized CNY, if source unit permits reliable conversion |

Rules:

- Dates are unique and strictly ascending in the stored file.
- Numeric values must be finite. Prices must be positive for a valid traded bar.
- Volume must be non-negative. Zero volume is allowed and means the ETF cannot be traded on that date in the backtest.
- Amount may be null only if the provider does not supply a reliable value; this must be reported in the manifest and must not be silently replaced with zero.
- Store sufficient decimal precision from the provider; do not round prices to display precision during ingestion.
- Do not synthesize missing daily bars or fill missing values by forward-filling.

### 5.3 Price adjustment and provenance

The canonical OHLC basis is forward-adjusted. The dataset must state:

- Adjustment mode: `forward`.
- Provider and endpoint/source identifier.
- Retrieval timestamp.
- Provider's adjustment semantics, when documented.
- Data coverage start/end dates.
- Any transformation applied by the project.
- Provider response/version metadata when available.

The project must not mix raw, backward-adjusted, and forward-adjusted OHLC within one accepted K-line series.

If the provider supplies only raw OHLC plus adjustment factors, the adapter may derive forward-adjusted OHLC only when the factor semantics and calculation are documented and testable. Otherwise that provider is not suitable for the canonical V1 price series.

Because forward-adjusted history may be revised when corporate actions occur, each full sync is a new data snapshot. A previous accepted Git commit remains the reproducible historical input for earlier research/backtests.

### 5.4 Amount and units

- Normalize fund scale to CNY and store it as `fund_scale_yuan`.
- Normalize K-line amount to CNY when source documentation supports a deterministic conversion.
- Store volume in shares, not lots or hands.
- Record original source units and conversion rules in source metadata.
- If units cannot be established confidently, fail validation rather than guessing.

## 6. ETF universe construction inputs

The data pipeline produces both the complete normalized metadata snapshot and a current-universe result.

Order of operations:

1. Validate and normalize metadata.
2. Apply explicit blacklist rules.
3. Apply eligibility rules, including the baseline scale threshold (CNY 300 million), product-type exclusions, and configured exceptions.
4. Resolve a canonical tracking-underlying identity.
5. Group eligible ETFs by that identity.
6. Keep the ETF with the largest latest fund scale in each group.
7. Record the decision for every candidate ETF.

Each universe decision should contain at least:

- ETF code and name.
- Tracking index code/name, if resolved.
- Latest scale in CNY.
- Included/excluded status.
- Decision reason (for example: selected-largest-in-group, blacklisted, below-minimum-scale, excluded-product-type, unresolved-tracking-identity, superseded-by-larger-ETF).
- Selected ETF code when excluded because another ETF is larger.
- Rule/configuration version.

Tie-breaking must be deterministic. Recommended default: compare normalized scale first, then choose the lexicographically smaller canonical ETF code. The tie-break is only for deterministic output; it does not imply a meaningful economic difference.

The universe manifest must record the metadata snapshot ID, blacklist/configuration version, eligibility-rule version, and generation timestamp.

## 7. Full-refresh synchronization contract

### 7.1 Run stages

A data-sync run has explicit states:

1. `started`
2. `metadata_fetched`
3. `metadata_validated`
4. `universe_built`
5. `klines_fetched`
6. `klines_validated`
7. `dataset_validated`
8. `published`
9. `feature_rebuild_requested` (or a recorded downstream failure)

A run may instead terminate as `failed` at any stage. Failure details must identify the stage, ETF/provider where applicable, and error category.

### 7.2 Staging and publication

- Download and normalize into a run-specific temporary staging directory.
- Do not modify accepted data paths during acquisition or validation.
- Validate every required ETF before publication.
- Publish the accepted metadata, universe, K-lines, and sync manifest together in one Git commit.
- The accepted dataset is identified by the publication commit SHA plus a unique `sync_id`.
- The commit is the immutable input reference for downstream runs. The current accepted dataset is the latest successful publication on the default branch.
- Staging files are not committed.
- If any required fetch or validation fails, do not publish any part of the candidate dataset; preserve the previous accepted commit/data.

This is an all-or-nothing repository publication contract. Git commit publication, rather than a sequence of per-file updates, is the boundary that makes a dataset accepted.

### 7.3 Completeness requirements

The pipeline must establish that each response is complete using provider-specific evidence where possible:

- All pages/cursors were consumed.
- Provider-reported total counts match retrieved counts, when available.
- Returned date range and record count are recorded.
- No duplicate dates exist.
- The latest returned date is plausible relative to the provider's latest available trading date.
- All ETFs in the candidate universe have a terminal fetch outcome.

Do not assume that every calendar weekday must have a bar. Market holidays, suspensions, newly listed ETFs, and provider coverage differences can produce legitimate gaps. The validator should flag suspicious gaps for review, using provider trading-date evidence where available, rather than inventing a trading calendar.

A source that cannot provide enough evidence to distinguish complete history from truncated history must be treated as a provider risk and explicitly reviewed before production use.

### 7.4 Empty, delisted, and newly listed products

The pipeline must distinguish:

- Confirmed no-history/empty response.
- ETF with no trading history yet.
- Delisted or terminated ETF absent from the latest metadata snapshot.
- Temporary provider/network failure.
- Unexpected missing K-line series for an ETF that the provider claims is covered.

The first three are domain outcomes and must be recorded; the latter two are not successful fetches. A newly built current universe should normally contain only currently eligible products, but metadata candidates and exclusion reasons remain inspectable.

A selected ETF with no K-line history must not be silently dropped. It must cause the run to fail or require an explicitly approved exception policy.

## 8. Validation rules

Validation is layered. Hard errors prevent publication; warnings are recorded and may be allowed only under documented thresholds.

### 8.1 Metadata validation

Hard errors:

- Missing or malformed canonical ETF code.
- Duplicate ETF codes in one snapshot.
- Missing required product name.
- Invalid numeric scale (negative, non-finite, or unparsable).
- Unknown unit for a value used in eligibility.
- Contradictory identity fields that cannot be normalized.

Review warnings:

- Missing tracking index code/name.
- Missing scale (candidate cannot pass eligibility).
- Unrecognized product type.
- Unexpected large change in scale versus previous accepted snapshot.
- Unusually large change in candidate ETF count.

### 8.2 K-line validation

Hard errors:

- Missing required date/OHLC/volume fields.
- Invalid date or duplicate date.
- Non-finite numeric values.
- Negative volume.
- Non-positive OHLC on a purported traded bar.
- Invalid OHLC relationship: `high < max(open, close, low)` or `low > min(open, close, high)`.
- Unsorted dates after normalization.
- Mixed adjustment modes or unknown price basis.
- Missing required selected ETF series, unless an explicit approved exception applies.

Warnings requiring review:

- Zero-volume bars.
- Large unexplained gaps between returned dates.
- Abrupt price/volume/amount outliers.
- Amount missing or implausible relative to volume and price.
- Sudden changes in history start/end dates or record counts.
- Material revisions to previously accepted historical bars.

Validation must not reject legitimate market events solely because they are unusual. Outlier checks should flag for review rather than apply arbitrary price-movement caps.

### 8.3 Cross-dataset validation

- Every universe-selected ETF has exactly one corresponding K-line file.
- No unselected ETF is accidentally included in the accepted current K-line set, unless explicitly retained as a documented support dataset.
- K-line file code matches the ETF code in its path and metadata.
- All series use the declared adjustment mode and units.
- Universe selection reasons are complete for every metadata candidate.
- Manifest counts and file lists match the staged dataset.

## 9. Storage layout

Recommended V1 layout:

```text
data/
├── raw/                         # Optional, only if raw payload retention is approved
│   └── <sync-id>/
├── market/
│   └── etf/
│       └── current.json         # Complete normalized metadata snapshot
├── universe/
│   └── current.json             # Current universe + all selection decisions
├── market/
│   └── kline/
│       ├── 510300.json          # One complete history file per ETF
│       └── 159915.json
└── manifests/
    └── data-sync/
        └── <sync-id>.json
```

The layout above is logical; avoid duplicating large datasets merely to create a snapshot directory. Git history plus the publication commit SHA provides immutable versioning for V1. If raw payload retention is not justified by size/licensing, retain normalized data and sufficient provenance instead.

### 9.1 K-line file shape

Illustrative shape (field names are normative; exact wrapper metadata may be finalized in implementation):

```json
{
  "schema_version": 1,
  "etf_code": "510300",
  "price_basis": "forward_adjusted",
  "volume_unit": "shares",
  "amount_unit": "CNY",
  "source": {
    "provider": "provider-id",
    "retrieved_at": "2026-12-18T00:00:00Z"
  },
  "data": [
    {
      "date": "2026-12-17",
      "open": 4.123,
      "high": 4.156,
      "low": 4.101,
      "close": 4.145,
      "volume": 12345678,
      "amount": 51000000
    }
  ]
}
```

The example is illustrative and does not select a provider or assert actual market data.

### 9.2 Sync manifest

Each successful or failed run should produce a manifest containing:

- `sync_id`, status, start/end timestamps.
- Executed code commit SHA and workflow run URL/ID.
- Provider IDs and relevant endpoint/dataset identifiers.
- Metadata record count and candidate/universe counts.
- K-line ETF count, total bar count, and per-ETF coverage (start/end/count).
- Adjustment mode and unit declarations.
- Validation summary: hard errors, warnings, and any approved exceptions.
- Published commit SHA (successful run only).
- Previous accepted commit/snapshot reference.
- Downstream feature workflow dispatch status/reference.

Failure manifests/log summaries should be retained as workflow artifacts even when no accepted dataset commit is created.

## 10. Downstream data-consumption contract

- Feature engineering reads only an accepted dataset commit.
- Research and backtesting read an explicitly pinned accepted data commit, not a moving working directory.
- The data layer exposes normalized ETF metadata, current universe, and K-line series through project-owned repository interfaces.
- Consumers must not fetch data from external providers directly.
- Consumers must not apply a second price adjustment.
- A successful data publication triggers full feature regeneration. Feature failure does not roll back the already accepted raw/normalized data snapshot; it leaves the prior accepted feature snapshot in place and reports the mismatch clearly.
- Research/backtest must reject incompatible data/feature snapshot combinations.

## 11. Operational and non-functional requirements

- Full sync is safe to rerun.
- At most one data-sync publication may run at a time.
- A feature job cannot consume a candidate/staging dataset.
- Provider retries are bounded and limited to transient failures; validation failures are not retried as network errors.
- Secrets, cookies, and API keys must be stored in GitHub Actions secrets/variables, never committed to the repository or written into manifests/logs.
- Logs must identify provider, ETF, stage, and error category without exposing credentials.
- Generated output must be deterministic for unchanged provider data and unchanged rules.
- Monitor repository size, Git history growth, Action duration, provider rate limits, and Pages payload size.
- No user-facing backend or local execution is introduced.

## 12. Acceptance criteria

The data layer is acceptable when:

1. A manually dispatched GitHub Action fetches a complete ETF metadata snapshot.
2. Metadata is normalized and validated into the project-owned schema.
3. The current ETF universe is generated deterministically with inclusion/exclusion reasons.
4. Every selected ETF receives a complete available daily K-line history using the declared forward-adjusted price basis.
5. Volume and amount units are explicit and normalized.
6. Duplicate dates, malformed bars, missing selected series, and incomplete provider pagination prevent publication.
7. All candidate files are staged and validated before one accepted-data Git commit is created.
8. A failed run leaves the previous accepted dataset unchanged and exposes a useful failure summary.
9. A successful run records a manifest and triggers full feature regeneration.
10. Feature, research, and backtest jobs can pin and report the accepted data commit used.
11. Provider-specific details are isolated behind replaceable adapters.

## 13. Review questions and proposed defaults

The following are the decisions that materially affect data correctness or implementation. Proposed defaults are recommendations, not silently approved requirements.

### Q1. Can Hongsehuojian satisfy the V1 data contract?

**Decision:** The V1 supplier is selected: Hongsehuojian provides both ETF metadata and daily K-lines.

**Why it still needs verification:** The public homepage confirms the service is an ETF/index market-information site, but does not by itself establish the exact API contract, full historical coverage, forward-adjustment semantics, pagination completeness, units, or automated-access terms.

**Proposed next step:** Implement a small provider-probe/evaluation first, using representative ETFs. Capture sanitized fixtures and verify the contract listed in Section 4.5 before running the full-universe sync.

**Decision needed:** Confirm that Hongsehuojian is the intended V1 source (recorded as selected); no alternative provider selection is required unless the probe exposes a blocking limitation.

### Q2. Should raw provider responses be stored in the repository?

**Why it matters:** Raw payloads improve auditability and allow re-normalization, but duplicate data increases repository size and may conflict with provider terms.

**Proposed default:** Do not commit all raw K-line payloads in V1. Store normalized accepted data, source identifiers, retrieval metadata, adjustment semantics, and validation summaries. Retain raw responses only as temporary Action artifacts when debugging, subject to provider terms.

**Decision needed:** Accept normalized-data-plus-provenance, or require raw snapshots.

### Q3. What is the required historical start date?

**Why it matters:** “Complete available history” depends on provider coverage and affects data size and research sample length.

**Proposed default:** Fetch the earliest history the selected provider can reliably return for each ETF; record per-ETF start date. Do not force all ETFs to share a common start date.

**Decision needed:** Accept provider-available full history, or define a fixed start date.

### Q4. How should forward-adjusted history revisions be handled?

**Why it matters:** Corporate actions may revise historical adjusted prices, changing previously calculated features and backtests.

**Proposed default:** Each full sync replaces the current accepted normalized dataset only after complete validation. Git preserves the prior accepted commit. Every research/backtest pins the exact data commit and records its adjustment basis.

**Decision needed:** Accept this snapshot model. No attempt will be made to freeze adjustment factors permanently across future syncs.

### Q5. What should happen when a selected ETF has no K-line history or the provider cannot retrieve it?

**Why it matters:** Silently skipping an ETF would make the published universe and K-line dataset inconsistent.

**Proposed default:** Temporary errors or unexplained empty responses fail the entire sync. A provider-confirmed no-history/delisted status is recorded explicitly; a selected ETF with no history still blocks publication until the universe rule or an explicit exception resolves it.

**Decision needed:** Accept strict all-or-nothing behavior, with no silent symbol omission.

### Q6. What is the canonical amount unit?

**Why it matters:** Sources may report amount in yuan, thousand yuan, or ten-thousand yuan; inconsistent units corrupt liquidity comparisons.

**Proposed default:** Normalize amount to CNY and preserve original unit/conversion metadata. If the source unit is undocumented or ambiguous, fail validation rather than guess.

**Decision needed:** Confirm CNY normalization.

### Q7. Should K-line files include wrapper metadata, or contain only a bare array?

**Why it matters:** Wrapper metadata makes the price basis, units, schema, and source explicit; a bare array is smaller and simpler.

**Proposed default:** Use a small wrapper object containing schema version, ETF code, price basis, units, source metadata, and the data array. This avoids relying on external documentation to interpret a file.

**Decision needed:** Approve wrapper object.

### Q8. How should material historical data corrections be treated?

**Why it matters:** A provider may revise old bars without corporate actions, or change its data pipeline. Silent changes can alter research results.

**Proposed default:** Compare the candidate full refresh with the previous accepted dataset. Record changed/deleted/added bar counts and a sample of material differences. Large unexplained revisions should block publication for review; small expected corrections may publish with a warning. Thresholds should be calibrated after provider selection.

**Decision needed:** Approve change detection, with exact thresholds deferred until real provider behavior is measured.

### Q9. Should metadata candidates with unresolved tracking-index identity be excluded automatically?

**Why it matters:** Incorrect grouping could cause the wrong ETF to represent an underlying.

**Proposed default:** Exclude unresolved candidates from automatic universe selection and expose them in the decision report for manual rule/configuration correction. Do not use fuzzy matching as an automatic fallback.

**Decision needed:** Approve strict identity handling.

## 14. Recommended review outcome

To approve this specification, the reviewer should:

- Confirm the established requirements in Section 2.
- Decide or accept the proposed defaults in Q2–Q9.
- Confirm Hongsehuojian as the V1 provider and accept a small hands-on provider probe as the gate before full synchronization.
- Leave exact validation thresholds, retry counts, and provider endpoint details for implementation after the provider is selected.

Once approved, the next design document should be the **Feature Engineering Specification**, using the normalized data contracts and immutable accepted-data commit defined here.
