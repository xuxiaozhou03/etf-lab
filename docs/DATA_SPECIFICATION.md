# ETF Quant Research Lab — Data Specification

> Status: Approved for V1 implementation
> Version: 0.2
> Scope: ETF metadata, current-universe construction inputs, and complete available daily K-line synchronization/storage.
> Related documents: `docs/PRODUCT_REQUIREMENTS.md`, `docs/SYSTEM_ARCHITECTURE.md`
> This document defines data contracts and operational guarantees for two independent synchronization tasks: ETF metadata and daily K-lines.

## 1. Purpose and boundaries

This specification defines how V1 acquires, normalizes, validates, publishes, and stores the data used by feature engineering, research, and backtesting.

In scope:

- ETF product metadata and latest fund scale required to construct the current ETF universe.
- Blacklist/eligibility inputs and the resulting current-universe snapshot.
- Complete available historical daily K-lines for every ETF selected into that universe.
- Full-history per-ETF retrieval, retry recovery, provenance, and reproducibility.
- Independent ETF metadata and K-line workflows, with K-line retries and targeted recovery.

Out of scope:

- Valuation data (PE/PB/PS), index constituents, individual-stock data, intraday data, and historical ETF-universe reconstruction.
- Recent-bars-only incremental K-line fetching (K-line runs fetch full available history for each selected ETF).
- Live quotes or trading.
- A permanent database or always-on data service.

V1 provider: **Hongsehuojian (红色火箭, hongsehuojian.com)** for both ETF metadata and daily K-lines. Provider-specific acquisition must sit behind a replaceable adapter and must not leak provider response formats into downstream modules. The provider is selected for V1. Endpoint behavior, historical coverage, adjustment semantics, units, completeness, and automated-access constraints will be verified during implementation and execution acceptance; this verification is not a prerequisite for approving this specification.

## 2. Confirmed product decisions

The following are treated as established requirements, not open questions:

1. Synchronization is initiated manually through separate GitHub Actions workflows.
2. ETF metadata synchronization fetches a complete metadata snapshot and rebuilds the current ETF universe.
3. K-line synchronization is a separate workflow that reads the latest accepted universe.
4. Each K-line request fetches the complete available history for the ETF being processed, not only recent bars.
5. K-line runs support retrying failed ETFs, synchronizing selected ETFs, and force-refreshing the full universe.
6. K-line publication is atomic per ETF: successful ETF files can be updated while failed ETF files remain unchanged.
7. Accepted data is stored in the Git repository and versioned by Git history.
8. Store one complete daily K-line JSON file per ETF.
9. K-line volume is expressed in shares. Amount uses the provider's documented currency unit and must be normalized consistently.
10. Forward-adjusted OHLC is the common price basis for features and simulated trading. Approximate return reproduction is sufficient; exact adjusted-price equality with another vendor is not required.
11. K-line available dates define the usable trading dates; V1 does not introduce a separate trading-calendar dependency.
12. The current ETF universe is used, with survivorship/look-ahead limitations disclosed. Historical universe membership is not reconstructed.
13. Accepted K-line changes trigger feature regeneration. A partial run must expose missing ETF data and must not be treated as a complete universe dataset.
14. V1 uses Hongsehuojian (红色火箭, `hongsehuojian.com`) as the single supplier for ETF metadata and daily K-lines.

## 3. Data flow

```text
ETF metadata workflow                         K-line workflow
----------------------                         --------------
Manual dispatch                               Manual dispatch
      |                                             |
Fetch complete metadata snapshot               Read accepted ETF universe
      |                                             |
Normalize + validate metadata                  Select ETFs by run mode
      |                                             |
Apply blacklist + eligibility                  Fetch complete available history
      |                                             |
Build current ETF universe                     Normalize + validate per ETF
      |                                             |
Publish metadata + universe                    Publish successful ETF files
      |                                             |
Publish status to Pages                        Record per-ETF outcomes
                                                    |
                                              Trigger feature rebuild when
                                              accepted K-line data changes
                                                    |
                                              Publish status to Pages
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
- Support independent ETF-level K-line fetch outcomes so one ETF failure does not invalidate successful ETF results.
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

Hongsehuojian is the approved V1 provider. Its coverage, adjustment semantics, units, completeness, operational stability, and applicable usage terms are verified through real interface tests during implementation/acceptance. Do not block design approval on a separate provider-research phase.

### 4.5 V1 Hongsehuojian integration

- Provider identifier: `hongsehuojian`.
- Website: `https://www.hongsehuojian.com/`.
- ETF metadata: use the site's ETF-list capability previously identified as `findListByEtf`; the exact request URL, parameters, pagination behavior, response fields, and scale units must be captured in a provider contract fixture during implementation.
- Daily K-lines: use Hongsehuojian's ETF historical daily K-line capability. The exact endpoint and its supported adjustment modes, date-range behavior, pagination/record limits, volume unit, and amount unit are not yet verified by the public page inspection. Do not guess an endpoint or assume forward-adjusted output. The probe must establish whether the provider's forward-adjusted series is stable and usable for approximate return reproduction; exact price equality with another vendor is not required.
- During implementation and execution acceptance, test the real interfaces with a small representative ETF sample. Capture sanitized request/response fixtures and verify metadata completeness; scale and tracking-index fields; earliest/latest K-line dates; total history; forward-adjustment semantics; volume/amount units; and behavior for empty, invalid, and throttled requests. This is an implementation/acceptance test, not a separate prerequisite research phase.
- V1 requires forward-adjusted OHLC. If Hongsehuojian cannot provide it directly, use provider-documented adjustment factors only if their semantics and transformation can be tested. Do not silently substitute raw or backward-adjusted prices.
- Acceptance compares representative-period returns against a trusted reference within a reasonable tolerance to be calibrated during the provider probe; it does not require every adjusted OHLC value to match another platform exactly.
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

### 7.1 Independent workflows and run modes

ETF metadata synchronization and K-line synchronization are separate GitHub Actions workflows.

**ETF metadata workflow** performs a complete metadata snapshot refresh, normalization, validation, eligibility filtering, and current-universe construction. It publishes the metadata snapshot and universe together only when that workflow's validation succeeds.

**K-line workflow** reads the latest accepted universe and supports three run modes:

- `retry_failed` (default): retry ETFs recorded as failed or incomplete by a prior K-line run. If no retryable failures are recorded, report that there is nothing to retry.
- `selected`: fetch the complete available history for one or more explicitly supplied ETF codes, even if they previously succeeded.
- `full_refresh`: fetch the complete available history for every ETF in the current accepted universe.

The workflow must validate and publish each ETF independently. A successful ETF file may be updated even when another ETF fails. A failed or invalid response must leave that ETF's previous accepted file untouched. The run itself is `partial` when some ETFs succeed and others fail, `success` when all requested ETFs succeed, and `failed` when no requested ETF can be accepted or the workflow cannot safely start.

Every run records its mode, requested ETF set, per-ETF terminal outcome, and accepted dataset references. Failure details identify the ETF, stage, provider, and error category.

### 7.2 Staging and publication

- Download and normalize each ETF into a run-specific temporary staging location.
- Never write an ETF's accepted file until that ETF's response has passed validation.
- Publish each successful ETF file atomically at the repository-commit level; failed ETF files remain unchanged.
- Keep the ETF metadata snapshot and current universe publication atomic within the metadata workflow.
- Write a run manifest containing all per-ETF outcomes, including failures, even when the run is partial.
- The accepted data reference is the Git commit SHA plus a unique `sync_id` (and, for K-lines, the per-ETF source/run record).
- Staging files are not committed.
- Serialize publication to prevent concurrent workflows from overwriting one another. Use a final rebase/retry or concurrency guard where appropriate.

The K-line workflow is intentionally not all-or-nothing across the entire ETF universe. Its atomicity boundary is one ETF file, while the run manifest records the aggregate outcome. This allows recovery without discarding successful work.

### 7.3 Completeness requirements

The pipeline must establish that each response is complete using provider-specific evidence where possible:

- All pages/cursors were consumed.
- Provider-reported total counts match retrieved counts, when available.
- Returned date range and record count are recorded.
- No duplicate dates exist.
- The latest returned date is plausible relative to the provider's latest available trading date.
- All ETFs requested by the current K-line run have a terminal fetch outcome.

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

A selected ETF with no K-line history must not be silently dropped. Its file remains missing/unavailable, the run records the failure, and the current universe is marked not fully data-ready until the issue is resolved or an explicit exception is approved.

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
- Missing or invalid K-line series for an ETF requested by the current run; this prevents publication of that ETF only, not other valid ETF files.

Warnings requiring review:

- Zero-volume bars.
- Large unexplained gaps between returned dates.
- Abrupt price/volume/amount outliers.
- Amount missing or implausible relative to volume and price.
- Sudden changes in history start/end dates or record counts.
- Material revisions to previously accepted historical bars.

Validation must not reject legitimate market events solely because they are unusual. Outlier checks should flag for review rather than apply arbitrary price-movement caps.

### 8.3 Cross-dataset validation

- Every universe-selected ETF must have a corresponding K-line file before it is considered ready for downstream research/backtesting. A partial K-line run may leave the accepted dataset in a not-ready state for newly added or still-missing ETFs; existing valid files remain usable only for explicitly compatible universe snapshots.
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
- Accepted metadata/universe changes and accepted K-line changes trigger feature regeneration. Feature failure does not roll back accepted data; it leaves the prior accepted feature snapshot in place and reports the mismatch clearly. A partial K-line run must identify the ETF coverage gaps, and downstream jobs requiring a complete universe must refuse to run until the required K-line files are available.
- Research/backtest must reject incompatible data/feature snapshot combinations.

## 11. Operational and non-functional requirements

- Both workflows are safe to rerun.
- At most one metadata publication and one K-line publication may modify accepted data at a time; K-line publication must serialize per repository to prevent lost updates.
- K-line retry mode is idempotent and retries only failed/incomplete ETFs from the recorded prior run.
- Selected and full-refresh modes can refresh previously successful ETFs, which is necessary because forward-adjusted historical bars may be revised after corporate actions.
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
4. The K-line workflow can retry failed ETFs, synchronize selected ETFs, and force-refresh the full universe.
5. Every accepted ETF K-line file contains complete available history using the declared forward-adjusted price basis.
6. Volume and amount units are explicit and normalized.
7. Duplicate dates, malformed bars, and incomplete provider pagination prevent publication of the affected ETF file.
8. A failed ETF leaves its previous accepted file unchanged; successful ETF files can still be published.
9. Every run records per-ETF outcomes and a useful failure summary.
10. Accepted K-line changes trigger feature regeneration; partial failures are clearly surfaced and must not be hidden.
11. Feature, research, and backtest jobs can pin and report the accepted data commit used.
12. Provider-specific details are isolated behind replaceable adapters.
12. Representative-period returns are approximately reproducible against a reference series; exact adjusted-price equality is not an acceptance requirement.

## 13. Review questions and proposed defaults

The following items record implementation defaults and details to validate. The V1 design direction is approved; these details may be calibrated during implementation when real provider behavior is observed.

### Q1. Can Hongsehuojian satisfy the V1 data contract?

**Decision:** The V1 supplier is selected: Hongsehuojian provides both ETF metadata and daily K-lines.

**Decision:** Hongsehuojian is confirmed as the V1 source for ETF metadata and forward-adjusted daily K-lines. No separate provider-selection or pre-development research phase is required.

**Implementation/acceptance:** Verify the actual endpoint contract, historical coverage, adjustment semantics, pagination completeness, units, and automated-access behavior by running real interface tests with a small representative ETF sample. If a blocking limitation is discovered, adjust the adapter or document the limitation based on test evidence.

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

**Proposed default:** A full-refresh or selected-ETF run replaces only the successfully validated ETF files; Git preserves prior commits. Retry mode targets failed ETFs only. Every research/backtest pins the exact data commit and records its adjustment basis.

**Decision needed:** Accept ETF-level publication and recovery. No attempt will be made to freeze adjustment factors permanently across future syncs.

### Q5. What should happen when a selected ETF has no K-line history or the provider cannot retrieve it?

**Why it matters:** Silently skipping an ETF would make the published universe and K-line dataset inconsistent.

**Proposed default:** Temporary errors or unexplained empty responses fail that ETF's fetch, while other valid ETF files may still be published. A provider-confirmed no-history/delisted status is recorded explicitly. The universe is not considered fully data-ready while a selected ETF lacks a valid K-line file, unless an explicit exception is approved.

**Decision needed:** Accept ETF-level failure isolation and explicit not-ready status, with no silent symbol omission.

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

Approval outcome:

- The V1 data-layer direction and the confirmed requirements in Section 2 are approved.
- ETF metadata and K-line synchronization are separate workflows.
- K-line supports retry-failed, selected-ETF, and full-refresh modes, with per-ETF validation/publication.
- Hongsehuojian is the default V1 provider for ETF metadata and forward-adjusted daily K-lines.
- Approximate return reproduction is the acceptance standard; exact adjusted-price equality is not required.
- Real interface behavior, exact endpoints, units, pagination, and validation thresholds are verified/calibrated during implementation and execution acceptance, not through a separate pre-development research phase.
- The remaining proposed defaults are the implementation baseline; evidence from execution may justify a documented adjustment.

The next design document should be the **Feature Engineering Specification**, using the normalized data contracts and immutable accepted-data commit defined here.
