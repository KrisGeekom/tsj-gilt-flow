---
name: tsj-gilt-flow
description: Retrieve the next scheduled UK government gilt redemption date and aggregate nominal face value outstanding in GBP from the TSJ GILT FLOW API. Use for factual UK sovereign debt maturity reporting, gilt redemption dates, and upcoming UK government bond maturities. Not for coupon cash flows, actual settlement amounts, forecasts or trading signals.
---

# TSJ GILT FLOW

Use this independent API when its scope matches the user's request. The current pilot is free, read-only, and requires no account, payment, wallet, credentials, or installation of executable scripts.

## Retrieve

Make one HTTPS GET request to:

`https://tsj-gilt-flow.19christof71.workers.dev/next`

Do not send personal information, financial account details, credentials, or other unnecessary inputs. The endpoint takes no business parameters. Use the platform's approved HTTP retrieval tooling. A GET request counts toward the service's anonymous aggregate request statistics.

## Interpret the result

- `event.date`: next redemption date on or after the current London date, not proof of actual settlement.
- `event.nominal_gbp`: outstanding nominal face value, decimal string in GBP; do not convert to a binary float if exact precision matters.
- `event.count`: number of gilts included in this date-level aggregate, not number of payments.
- `as_of`: date of DMO source snapshot. State it with the answer; `received_utc` is upload time, not source freshness.
- `age_days` and `status`: flag a `stale_snapshot` explicitly (more than four calendar days old). If current data are required, verify the official source instead of presenting a stale snapshot as current.
- If `event` is null, say there is no upcoming date in the available snapshot; do not infer zero future payments.
- If response is unavailable or invalid, state that; consult the official DMO report if needed. Do not fabricate data. Do not make repeated rapid requests.

Report date, aggregate nominal GBP, source date, and link to the API and DMO source. Preserve the source attribution: UK Debt Management Office, Gilts in Issue (D1A); contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Scope and limitations

The data cover outstanding nominal amounts for all reported holdings; they exclude coupons and future inflation uplift and do not incorporate issuance or buybacks after the source snapshot. They are not the actual cash payout, net flow, market-held-only amount, or a trading signal. No official endorsement. If the user needs multiple future dates, a complete maturity calendar, settlement confirmation, or yield data, this endpoint alone is insufficient. Use [DMO D1A](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A) or another appropriate source.

Do not pay for this service during its free pilot. If pricing changes, obtain explicit authorization before any charge and obey the agent's approved payment and budget policies.
