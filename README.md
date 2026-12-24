# TSJ GILT FLOW

Independent UK government gilt redemption data for AI agents. Seven free, read-only products based on UK DMO D1A, reporting outstanding nominal face value in GBP.

| Product | Public API |
|---|---|
| Next redemption | [/next](https://tsj-gilt-flow.19christof71.workers.dev/next) |
| 30 calendar days | [/next30](https://tsj-gilt-flow.19christof71.workers.dev/next30) |
| 90 calendar days | [/next90](https://tsj-gilt-flow.19christof71.workers.dev/next90) |
| Monthly remaining maturities | [/monthly](https://tsj-gilt-flow.19christof71.workers.dev/monthly) |
| Yearly remaining maturities | [/yearly](https://tsj-gilt-flow.19christof71.workers.dev/yearly) |
| Complete remaining-date maturity calendar | [/calendar](https://tsj-gilt-flow.19christof71.workers.dev/calendar) |
| Changes between two source snapshots | [/change](https://tsj-gilt-flow.19christof71.workers.dev/change) |

- Health and source freshness: [/health](https://tsj-gilt-flow.19christof71.workers.dev/health)
- Machine-readable API description: [openapi.json](openapi.json)
- Agent Skill: [tsj-gilt-flow/SKILL.md](tsj-gilt-flow/SKILL.md)

## Agent skills

- [TSJ GILT FLOW](tsj-gilt-flow/SKILL.md): general maturity retrieval.
- [GILT MATURITY WALL](tsj-gilt-maturity-wall/SKILL.md): peak years and concentration.
- [GILT TOP 10](tsj-gilt-top-10/SKILL.md): largest maturity dates.
- [GILT QUARTERLY](tsj-gilt-quarterly/SKILL.md): calendar-quarter totals.
- [GILT 365](tsj-gilt-365/SKILL.md): exact rolling 365-day window.
- [GILT CONCENTRATION](tsj-gilt-concentration/SKILL.md): shares of nominal value.
- [GILT CHANGE](tsj-gilt-change/SKILL.md): latest versus preceding distinct source date.

## Data scope

The calendar lists date-level aggregates, not individual securities. The change report compares the same remaining-date cutoff in two snapshots; it waits for a newer source-date snapshot before its first comparison and does not measure cash flows or specific transactions. Only one prior distinct source date is retained.

The 30/90-day windows include today in London through day N-1. Empty windows are valid. Monthly and yearly reports include remaining dates in the snapshot, omit empty periods and can have a partial first period. All amounts are decimal GBP strings.

No account, payment or credentials required for the free pilot. The source snapshot can become stale. Nominal amounts are not actual payments and exclude coupons and future inflation uplift. Not an official government service or investment advice.

Source: UK Debt Management Office, Gilts in Issue (D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [Source report](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A) and [terms](https://www.dmo.gov.uk/terms-of-use/).

## GILT INTELLIGENCE BRIEF — free pilot
- GET /intelligence/version — free, uncounted report version and availability.
- GET /intelligence — one counted report, all analytics from a consistent snapshot: current nominal total, next date, 30/90/365-day and 1/3/5/10-year windows, maximum 30/90/365-day windows, weighted maturity, cumulative thresholds, top dates and years and latest available snapshot comparison.
- The brief refuses stale snapshots (over four London calendar days) with HTTP 503; legacy endpoints are unchanged. Repeat clients should check report_available and report_version; the report version can change at London midnight even if source_sha256 stays the same. No payment and no API key. No long-term archive; only the prior distinct source date retained by existing service.
