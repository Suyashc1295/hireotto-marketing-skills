---
name: google-ads-weekly-optimization
description: Review mature Google Ads performance, search terms, keyword and ad opportunities, Search visibility and prioritized optimization candidates.
---

# Google Ads weekly optimization review

This is a read-only Google Ads workflow using HireOtto. Use the authorized Google Ads account requested by the user. Reuse a confirmed customer ID; otherwise use list_accessible_accounts once and ask if the intended account is ambiguous. Do not modify advertising entities, budgets, bids, targeting, or settings. Do not automatically expand to other platforms. Check outer and nested errors, coverage, dates, currency, and available evidence. Report incomplete data honestly, and stop on permission or entitlement errors without repeated retries. Audit findings are candidates for review, not automatic changes.

## Workflow

1. Confirm target KPIs, date windows and conversion lag when provided. Default to the last seven days and the preceding comparable period for overall performance; the audit uses a separate 30-day search-term lookback excluding the latest three days unless changed.
2. Run weekly_optimization_audit once with customer_id and appropriate date ranges. Preserve the audit's bounded candidate thresholds, or adapt to supplied CPA, conversion and spend context where supported.
3. Review conversion and CPA changes, Search impression share, waste candidates, converting queries not already added, weak keywords, Manual CPC bid-review candidates and creative/disapproval findings. Account for conversion delay, low samples, query coverage and campaign objectives.
4. Present the highest-impact opportunities first, with identifiers, observed metrics, proposed action and why it matters. Negative keywords are proposals: assess semantic relevance and match-type scope, not just zero conversions. Do not change campaigns in this workflow.
5. Include data coverage, limitations, actual or estimated credit use and export links only when useful. Suggest focused follow-up reads if material uncertainty remains rather than repeating the entire audit.

Example request: "Run a weekly Google Ads optimization review and prioritize wasted search spend and keyword opportunities."
