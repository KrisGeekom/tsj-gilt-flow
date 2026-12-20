---
name: tsj-gilt-concentration
description: Measure how remaining UK government gilt nominal maturity value is distributed across calendar months or years, date ranges, and maturity buckets. Use for concentration shares, not trading or credit risk scores.
version: 1.0.0
summary: Percentage distribution of remaining UK gilt maturities.
tags:
- finance
- research
- data-analysis
- uk-government-bonds
---

# TSJ GILT CONCENTRATION

Primary endpoint: https://tsj-gilt-flow.19christof71.workers.dev/yearly

## Analysis

Require group_by year and periods with YYYY, count, date_count and nominal_gbp. Default buckets: remaining current calendar year Y; Y+1 to Y+5; Y+6 to Y+10; Y+11 onward. Use exact sums, divide by full remaining nominal_gbp, round shares only for display. If user wants month-level shares, use /monthly instead of /yearly and group by YYYY-MM. For custom complete calendar years/months, specify whether denominator is all remaining amounts or selected range (default all remaining). For arbitrary day boundaries, use /calendar and filter by exact dates instead. Report shares with denominators, nominal amounts and bucket periods; no division by zero. Label partial first period and omitted empty periods. A concentration share does not indicate default risk or actual financing needs.

## Retrieval and validation

Use approved HTTPS retrieval tooling, no credentials or extra software. Make one read-only GET to the endpoint specified above. No account data or personal data should be transmitted. The free pilot counts requests in aggregate statistics. Do not authorize charges.

Require successful JSON with `live_data: true`, `status` of `snapshot` or `stale_snapshot`, valid `as_of` and `remaining_from` dates, and the expected schema. If the API fails, data are missing or validation fails, report that; never substitute zero or invent figures. Mark stale data (status stale_snapshot or age_days above four London calendar days), and verify against DMO when current data are required. Use decimal or integer-pence arithmetic, not binary floats. For calendar and period reports, verify unique valid dates/periods, nonnegative decimal GBP strings, and agreement of summed amounts with the reported top-level nominal_gbp. Valid empty data with total zero are not an error. State as_of, remaining_from, units, scope and source freshness.

All amounts are outstanding nominal face value across reported holdings, not actual payments. They exclude coupons, future inflation uplift and issuance or buybacks after the snapshot. No official endorsement, trading signal or investment recommendation.

Source: [UK Debt Management Office, Gilts in Issue (D1A)](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [DMO terms](https://www.dmo.gov.uk/terms-of-use/). Link to the API endpoint used.
