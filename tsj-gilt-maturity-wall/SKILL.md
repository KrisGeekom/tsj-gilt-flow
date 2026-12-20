---
name: tsj-gilt-maturity-wall
description: Analyze the concentration of scheduled UK government gilt maturities by calendar year using the TSJ GILT FLOW API. Rank peak maturity years, calculate nominal GBP concentration shares, compare near-term and long-term maturity buckets, and identify the largest consecutive three-year maturity window. Use for factual UK sovereign debt maturity-wall analysis, not refinancing forecasts, actual cash payments, yields or trading advice.
version: "1.0.0"
summary: Rank peak UK gilt maturity years and measure maturity concentration using public DMO data.
tags:
  - finance
  - research
  - data-analysis
  - uk-government-bonds
---

# TSJ GILT MATURITY WALL

Produce an analytical briefing from one read-only HTTPS GET to:

https://tsj-gilt-flow.19christof71.workers.dev/yearly

The API is independent, free during the pilot and requires no credentials, payment or additional installation. Use approved HTTP retrieval tools. Do not send personal data or financial account information. A request contributes to aggregate service counters. Do not call unrelated endpoints or repeatedly fetch the same snapshot.

## Validate the snapshot

- Require a successful response with JSON, `live_data: true`, `group_by: "year"`, a valid `as_of` date, `remaining_from` date, `status` of `snapshot` or `stale_snapshot`, and a `periods` array.
- Each period has a distinct four-digit calendar year (`period`), nonnegative `nominal_gbp` as a two-decimal GBP string, `count` (source records), and `date_count` (distinct scheduled dates). Reject malformed or duplicate periods and years before the year of `remaining_from`.
- Sum period amounts using decimal or integer-pence arithmetic and reconcile with top-level `nominal_gbp`. If the data do not reconcile, report the discrepancy and do not manufacture a ranking.
- Use `as_of` for source freshness, not the upload time. If `status` is `stale_snapshot` or `age_days` exceeds four London calendar days, visibly flag the stale snapshot; verify against the official source if current information is required. A real snapshot is not live market data.
- A valid empty array with zero total means no remaining maturities reported in the snapshot. Do not calculate shares with a zero denominator. Failed retrieval, missing snapshot, invalid JSON or no-data response is not evidence of zero maturities.

## Analyze the maturity wall

Default scope is all remaining maturity dates in the snapshot, from `remaining_from` (today in London). If the user chooses a year range, filter the data and label the range and denominator explicitly.

1. Sum the nominal amounts in the selected scope. Rank the five largest reported annual totals (or fewer if fewer exist), descending by amount, with earlier year first to break ties. Compute each year's percentage of the selected-scope total and the combined top-five share. For a requested top N, use N instead and label it.
2. For the default full-horizon report, let Y be the year of `remaining_from`. Compare these mutually exclusive buckets: current calendar year (remaining dates only), Y+1 through Y+5, Y+6 through Y+10, and Y+11 onward through the last year reported in the snapshot. Report nominal GBP and shares of the full-horizon total. If a bucket has no dates reported, label it as such; do not imply that future issuance cannot change it.
3. Find the highest nominal total in any three consecutive calendar years fully contained in the selected scope, treating omitted years within the reported horizon as no maturities listed. For full-horizon analysis use the interval from the year of `remaining_from` through the last reported year. Break equal totals by earliest starting year. If fewer than three calendar years are available, omit this metric. The first year may be partial.
4. Round percentages only after calculation (normally two decimals). Preserve exact GBP totals or clearly label rounded displays in GBP billions. Do not confuse high maturity concentration with distress, a probability of default or predicted funding requirements.

## Present a concise briefing

- Scope, source snapshot date, source age/freshness and remaining-from date.
- Total nominal outstanding GBP for that scope.
- Ranked table: calendar year, nominal GBP, share of scope, distinct dates and source record count.
- Near/long-term buckets and peak three-year window where applicable.
- One factual observation tied to the computed figures. Optionally show a clearly labelled chronological bar chart if requested and supported by the agent.
- Include source links and the attribution below. Never present an old illustrative result as current data.

## Interpretation and attribution

All values are aggregate outstanding nominal face value across reported holdings, not actual redemption payments or market-held-only amounts. Dates before the remaining-from date are excluded; the first calendar year may be partial. Empty years are omitted by the API. The snapshot excludes coupons, future inflation uplift, and issuance or buybacks after its source date. It is not a full history or forecast of future debt stock, refinancing needs, future issuance, net cash flows or trading signals. No official endorsement or investment recommendation.

Source: [UK Debt Management Office, Gilts in Issue (D1A)](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). See [DMO terms of use](https://www.dmo.gov.uk/terms-of-use/). API: [TSJ GILT FLOW yearly report](https://tsj-gilt-flow.19christof71.workers.dev/yearly).

If the API fails, state the limitation and consult the official source if available; do not fabricate amounts. Do not authorize charges; if service pricing changes, obtain the user's explicit approval and follow their budget and payment policies.
