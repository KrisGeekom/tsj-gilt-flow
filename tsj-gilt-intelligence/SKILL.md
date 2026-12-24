---
name: tsj-gilt-intelligence
description: Retrieve a consolidated UK gilt maturity report from TSJ GILT FLOW, including maturity concentrations, nominal-weighted maturity and changes from the previous available source date. Check freshness and version before repeat requests.
---

# TSJ GILT Intelligence Brief

Use GET https://tsj-gilt-flow.19christof71.workers.dev/intelligence/version first. If report_available is false, do not request the brief; report unavailability. If you already have the matching report_version, reuse it. Otherwise GET https://tsj-gilt-flow.19christof71.workers.dev/intelligence. Or use MCP tools gilt_intelligence_version and gilt_intelligence_brief, with no arguments.

Free pilot; no payment, account or key. Do not send coordinates or credentials. Do not repeatedly retry HTTP 503. Report the source date, freshness, source and attribution, outstanding nominal GBP basis, and limitations. Do not add overlapping horizons; peak windows are descriptive and not financial risk measures. Weighted maturity is not duration. Comparison covers only one earlier distinct source date, not money flows. A missing comparison is not zero change. No official endorsement or investment advice.
