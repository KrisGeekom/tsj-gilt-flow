---
name: tsj-gilt-change
description: Compare the latest and preceding distinct source-date snapshots of UK government gilt maturity nominal values using TSJ GILT FLOW. Identify increases and decreases by remaining maturity date, not cash flows or causes of transactions.
version: 1.0.0
summary: Nominal maturity changes between two source snapshots.
tags:
- finance
- research
- data-analysis
- uk-government-bonds
---

# TSJ GILT CHANGE

Primary endpoint: https://tsj-gilt-flow.19christof71.workers.dev/change

## Analysis

If HTTP 503 with comparison_status waiting_for_next_snapshot, tell the user that there is no retained earlier distinct-date snapshot yet; no comparison is possible. Do not retry repeatedly. When available, require comparison_status available, previous_as_of < current_as_of, current_as_of=as_of, comparison_from=remaining_from, and changes array with unique YYYY-MM-DD dates, previous/current presence flags, previous/current nominal GBP and signed delta_nominal_gbp. Check each delta equals current minus previous, verify absent dates carry zero represented nominal, and reconcile sum of deltas with top-level delta, which must equal current_nominal_gbp minus previous_nominal_gbp. A valid zero-change comparison is not missing data. Show both source dates, common cutoff, previous/current total, signed difference, and up to ten largest absolute changes by date (earlier date first on ties). Identify if a date is newly listed or no longer listed rather than attributing a cause. This compares only dates on or after the same current London cutoff in both snapshots; maturities before cutoff are excluded so elapsed maturities are not counted as changes. Only one previous distinct source date is retained; no historical time series, and no measured purchases, issuance or cash flows. Same-date source corrections are not presented as separate source-date comparisons.

## Retrieval and validation

Use approved HTTPS retrieval tooling, no credentials or extra software. Make one read-only GET to the endpoint specified above. No account data or personal data should be transmitted. The free pilot counts requests in aggregate statistics. Do not authorize charges.

Require successful JSON with `live_data: true`, `status` of `snapshot` or `stale_snapshot`, valid `as_of` and `remaining_from` dates, and the expected schema. If the API fails, data are missing or validation fails, report that; never substitute zero or invent figures. Mark stale data (status stale_snapshot or age_days above four London calendar days), and verify against DMO when current data are required. Use decimal or integer-pence arithmetic, not binary floats. For calendar and period reports, verify unique valid dates/periods, nonnegative decimal GBP strings, and agreement of summed amounts with the reported top-level nominal_gbp. Valid empty data with total zero are not an error. State as_of, remaining_from, units, scope and source freshness.

All amounts are outstanding nominal face value across reported holdings, not actual payments. They exclude coupons, future inflation uplift and issuance or buybacks after the snapshot. No official endorsement, trading signal or investment recommendation.

Source: [UK Debt Management Office, Gilts in Issue (D1A)](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [DMO terms](https://www.dmo.gov.uk/terms-of-use/). Link to the API endpoint used.
