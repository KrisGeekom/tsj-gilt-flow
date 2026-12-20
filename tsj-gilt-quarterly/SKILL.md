---
name: tsj-gilt-quarterly
description: Aggregate UK government gilt maturities by calendar quarter from monthly nominal GBP totals. Use for quarterly maturity calendars and comparison of outstanding sovereign debt maturity amounts.
version: 1.0.0
summary: Quarterly UK gilt maturity totals.
tags:
- finance
- research
- data-analysis
- uk-government-bonds
---

# TSJ GILT QUARTERLY

Primary endpoint: https://tsj-gilt-flow.19christof71.workers.dev/monthly

## Analysis

Require group_by month and periods with YYYY-MM period, nominal_gbp, date_count and count. Group by calendar year and quarter Q1 January–March, Q2 April–June, Q3 July–September, Q4 October–December. Sum exact amounts and counts, sort chronologically, and reconcile all quarter totals with the source total. Default show next eight calendar quarters including current quarter, and label that scope; on request show all. Empty quarters mean no dates reported in that interval, not future certainty. The first quarter includes only remaining dates on or after remaining_from. Provide quarterly GBP table and selected-window total; optionally chart on request. If the requested scope extends beyond the last reported date, say so.

## Retrieval and validation

Use approved HTTPS retrieval tooling, no credentials or extra software. Make one read-only GET to the endpoint specified above. No account data or personal data should be transmitted. The free pilot counts requests in aggregate statistics. Do not authorize charges.

Require successful JSON with `live_data: true`, `status` of `snapshot` or `stale_snapshot`, valid `as_of` and `remaining_from` dates, and the expected schema. If the API fails, data are missing or validation fails, report that; never substitute zero or invent figures. Mark stale data (status stale_snapshot or age_days above four London calendar days), and verify against DMO when current data are required. Use decimal or integer-pence arithmetic, not binary floats. For calendar and period reports, verify unique valid dates/periods, nonnegative decimal GBP strings, and agreement of summed amounts with the reported top-level nominal_gbp. Valid empty data with total zero are not an error. State as_of, remaining_from, units, scope and source freshness.

All amounts are outstanding nominal face value across reported holdings, not actual payments. They exclude coupons, future inflation uplift and issuance or buybacks after the snapshot. No official endorsement, trading signal or investment recommendation.

Source: [UK Debt Management Office, Gilts in Issue (D1A)](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [DMO terms](https://www.dmo.gov.uk/terms-of-use/). Link to the API endpoint used.
