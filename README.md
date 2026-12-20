# TSJ GILT FLOW

Independent UK government gilt redemption data for AI agents. Five free, read-only products based on UK DMO D1A, reporting outstanding nominal face value in GBP.

| Product | Public API |
|---|---|
| Next redemption | [/next](https://tsj-gilt-flow.19christof71.workers.dev/next) |
| 30 calendar days | [/next30](https://tsj-gilt-flow.19christof71.workers.dev/next30) |
| 90 calendar days | [/next90](https://tsj-gilt-flow.19christof71.workers.dev/next90) |
| Monthly remaining maturities | [/monthly](https://tsj-gilt-flow.19christof71.workers.dev/monthly) |
| Yearly remaining maturities | [/yearly](https://tsj-gilt-flow.19christof71.workers.dev/yearly) |

- Health and source freshness: [/health](https://tsj-gilt-flow.19christof71.workers.dev/health)
- Machine-readable API description: [openapi.json](openapi.json)
- Agent Skill: [tsj-gilt-flow/SKILL.md](tsj-gilt-flow/SKILL.md)

The 30/90-day windows include today in London through day N-1. Empty windows are valid. Monthly and yearly reports include remaining dates in the snapshot, omit empty periods and can have a partial first period. All amounts are decimal GBP strings.

No account, payment or credentials required for the free pilot. The source snapshot can become stale. Nominal amounts are not actual payments and exclude coupons and future inflation uplift. Not an official government service or investment advice.

Source: UK Debt Management Office, Gilts in Issue (D1A). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). [Source report](https://www.dmo.gov.uk/data/pdfdatareport?reportCode=D1A) and [terms](https://www.dmo.gov.uk/terms-of-use/).
