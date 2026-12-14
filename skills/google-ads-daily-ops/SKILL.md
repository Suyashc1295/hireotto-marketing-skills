---
name: google-ads-daily-ops
description: Check Google Ads delivery interruptions, spend changes, serving diagnostics and shared-budget pacing for daily or short-period operational reviews.
---

# Google Ads daily operations review

This is a read-only Google Ads workflow using HireOtto. Use the authorized Google Ads account requested by the user. Reuse a confirmed customer ID; otherwise use list_accessible_accounts once and ask if the intended account is ambiguous. Do not modify advertising entities, budgets, bids, targeting, or settings. Do not automatically expand to other platforms. Check outer and nested errors, coverage, dates, currency, and available evidence. Report incomplete data honestly, and stop on permission or entitlement errors without repeated retries. Audit findings are candidates for review, not automatic changes.

## Workflow

1. Resolve the requested period and account timezone; default to yesterday as a complete reporting day. Use explicit dates for recurring comparisons where practical.
2. Run daily_ops_audit once, with customer_id and date_range. The default baseline is the preceding 14 days. Keep the supplied pacing/spend thresholds unless the user requests alternatives. Include paused campaigns only when relevant.
3. Interpret serving diagnostics, budget-group pacing, spend spikes and declines, stopped delivery and current versus baseline activity. Shared budgets must not be counted separately for every campaign. Daily spending can legitimately vary around the daily budget; pacing flags alone do not establish overspending over a billing period.
4. Return a concise severity-ranked exception list with campaign/budget identifiers, observed and comparison values, explanations supported by evidence, and recommended checks. Distinguish delivery/configuration evidence from hypotheses. Avoid unnecessary follow-up calls; propose a bounded follow-up if needed. Report observed or estimated credits and coverage.

Example request: "Check yesterday's Google Ads delivery and budget pacing. Which campaigns need attention?"
