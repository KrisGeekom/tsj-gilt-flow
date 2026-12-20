---
name: tsj-gilt-365
description: Generate an exact rolling 365-calendar-day schedule of upcoming UK government gilt maturity dates and total outstanding nominal face value in GBP. Use for a next-year rolling window, not calendar-year totals.
version: 1.0.0
summary: Rolling 365-day gilt maturity calendar.
tags:
- finance
- research
- data-analysis
- uk-government-bonds
---

# TSJ GILT 365

Primary endpoint: https://tsj-gilt-flow.19christof71.workers.dev/calendar

## Analysis

Require events with unique dates, count and nominal_gbp. Let start=remaining_from (London date) and end=start plus 364 calendar days, inclusive. Use calendar date arithmetic, not elapsed hours. Filter start<=date<=end, sort ascending, and sum exact nominal GBP and source counts. Return window boundaries, number of dates, total GBP and date-level table. If none match, report zero listed maturities rather than zero guaranteed payments. For example, 2026-12-20 to 2027-12-19 inclusive. Do not use monthly totals at the window boundaries.

## Retrieval and validation

Use approved HTTPS retrieval tooling, no credentials or extra software. Make one read-only GET to the endpoint specified above. No account data or personal data should be transmitted. The free pilot counts requests in aggregate statistics. Do not authorize charges.

Require successful JSON with `live_data: true`, `status` of `snapshot` or `stale_snapshot`, valid `as_of` and `remaining_from` dates, and the expected schema. If the API fails, data are missing or validation fails, report that; never substitute zero or invent figures. Mark stale data (status stale_snapshot or age_days above four London calendar days), and verify against DMO when current data are required. Use decimal or integer-pence arithmetic, not binary floats. For calendar and period reports, verify unique valid dates/periods, nonnegative decimal GBP strings, and agreement of summed amounts with the reported top-level nominal_gbp. Valid empty data with total zero are not an error. State as_of, remaining_from, units, scope and source freshness.

All amounts are outstanding nominal face value across reported holdings, not actual payments. They exclude coupons, future inflation uplift and issuance or buybacks after the snapshot. No official endorsement, trading signal or investment recommendation.

Source: [UK Debt Management Office, Gilts in Issue (D1A)](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [DMO terms](https://www.dmo.gov.uk/terms-of-use/). Link to the API endpoint used.
