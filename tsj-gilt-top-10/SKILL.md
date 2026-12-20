---
name: tsj-gilt-top-10
description: Rank the ten largest upcoming UK government gilt maturity dates by outstanding aggregate nominal GBP. Use for the largest individual scheduled dates, not individual gilt issues or annual maturity rankings.
version: 1.0.0
summary: Ten largest reported upcoming gilt maturity dates.
tags:
- finance
- research
- data-analysis
- uk-government-bonds
---

# TSJ GILT TOP 10

Primary endpoint: https://tsj-gilt-flow.19christof71.workers.dev/calendar

## Analysis

Expected response: `events` with date (YYYY-MM-DD), count and nominal_gbp, plus total nominal_gbp, count and date_count. Use remaining dates only. Sort by exact nominal GBP descending, breaking ties by earlier date. Return up to ten (or user-requested N), date, amount and count of source records. Compute combined nominal value and share of the total remaining nominal value if nonzero. Label clearly: dates aggregate all gilts maturing that day; this does not rank individual securities or actual payments.

## Retrieval and validation

Use approved HTTPS retrieval tooling, no credentials or extra software. Make one read-only GET to the endpoint specified above. No account data or personal data should be transmitted. The free pilot counts requests in aggregate statistics. Do not authorize charges.

Require successful JSON with `live_data: true`, `status` of `snapshot` or `stale_snapshot`, valid `as_of` and `remaining_from` dates, and the expected schema. If the API fails, data are missing or validation fails, report that; never substitute zero or invent figures. Mark stale data (status stale_snapshot or age_days above four London calendar days), and verify against DMO when current data are required. Use decimal or integer-pence arithmetic, not binary floats. For calendar and period reports, verify unique valid dates/periods, nonnegative decimal GBP strings, and agreement of summed amounts with the reported top-level nominal_gbp. Valid empty data with total zero are not an error. State as_of, remaining_from, units, scope and source freshness.

All amounts are outstanding nominal face value across reported holdings, not actual payments. They exclude coupons, future inflation uplift and issuance or buybacks after the snapshot. No official endorsement, trading signal or investment recommendation.

Source: [UK Debt Management Office, Gilts in Issue (D1A)](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [DMO terms](https://www.dmo.gov.uk/terms-of-use/). Link to the API endpoint used.
