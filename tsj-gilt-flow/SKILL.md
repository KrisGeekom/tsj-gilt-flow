---
name: tsj-gilt-flow
description: Retrieve UK government gilt redemption dates and aggregate nominal face value outstanding in GBP using the TSJ GILT FLOW API. Use for next gilt redemption, 30-day or 90-day maturity windows, monthly maturity schedules, and yearly UK sovereign debt maturity totals. Not for coupon cash flows, actual settlement amounts, forecasts or trading signals.
---

# TSJ GILT FLOW

Use this independent API when its scope matches the user's request. The current pilot is free, read-only, and requires no account, payment, wallet, credentials, or installation of executable scripts.

## Choose one endpoint

Base URL: `https://tsj-gilt-flow.19christof71.workers.dev`.

| User intent | HTTPS GET path |
|---|---|
| Next redemption date | `/next` |
| Dates and totals for the next 30 calendar days | `/next30` |
| Dates and totals for the next 90 calendar days | `/next90` |
| Remaining maturity amounts grouped by month | `/monthly` |
| Remaining maturity amounts grouped by year | `/yearly` |
| Source freshness and availability only | `/health` |

Use approved HTTP retrieval tooling. Make one GET to the most appropriate endpoint; do not call all endpoints unless the user needs all reports. No business parameters or credentials are required. Do not send personal or financial account data. Data requests count toward anonymous aggregate service statistics.

## Interpret the result

- `as_of` is the official source snapshot date; state it in the answer. `received_utc` is upload time, not source freshness.
- `status` and `age_days` indicate freshness. Explicitly label `stale_snapshot` (more than four London calendar days old); verify the official source when current data are needed.
- `event` on /next is a single date-level aggregate, or null if the snapshot has no upcoming date.
- /next30 and /next90 return `events`, totals, `remaining_from` (today in London) and `through_inclusive` (today + N-1 days). An empty array with nominal_gbp "0.00" means no matching maturity dates in the available snapshot, not a service failure or proof of zero actual payments.
- /monthly and /yearly return `periods` with YYYY-MM or YYYY keys. Each period includes only dates on or after today's London date; empty periods are omitted and the first period may be partial.
- `nominal_gbp` is the aggregate nominal outstanding face value, represented as a decimal string in GBP. For exact arithmetic avoid binary floating point.
- `count` is the number of gilt source records represented, not the number of payments. `date_count` is the number of distinct included dates.
- A failed HTTP response, missing snapshot, or invalid JSON is not zero data. State the problem, use the official source if appropriate, and avoid repeated rapid calls.

Report date or period, aggregate nominal GBP, source date and limitations. Include links to the chosen API endpoint and DMO. Preserve attribution: UK Debt Management Office, Gilts in Issue (D1A); contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Scope and limitations

Outstanding nominal face values cover all reported holdings; they exclude coupons and future inflation uplift and do not incorporate issuance or buybacks after the source snapshot. They are not actual cash payouts, net flows, market-held-only amounts or trading signals. No official endorsement. For full historical schedules, individual gilt details, actual settlement confirmation, or yields, consult [DMO D1A](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A) or another appropriate source.

Do not pay for this service during its free pilot. If pricing changes, obtain explicit authorization before any charge and obey the agent's approved payment and budget policies.
