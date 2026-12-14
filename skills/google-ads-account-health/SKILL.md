---
name: google-ads-account-health
description: Audit Google Ads account structure, campaign settings, Quality Score, match types, negative keywords, geography, device performance and Search visibility.
---

# Google Ads account health review

This is a read-only Google Ads workflow using HireOtto. Use the authorized Google Ads account requested by the user. Reuse a confirmed customer ID; otherwise use list_accessible_accounts once and ask if the intended account is ambiguous. Do not modify advertising entities, budgets, bids, targeting, or settings. Do not automatically expand to other platforms. Check outer and nested errors, coverage, dates, currency, and available evidence. Report incomplete data honestly, and stop on permission or entitlement errors without repeated retries. Audit findings are candidates for review, not automatic changes.

## Workflow

1. Identify the account and the requested structural review scope. Default to the last 90 days with the preceding comparable period unless the user specifies dates.
2. Run account_health_audit once. Include the optional ad-copy review only if relevant. Use include_checklist if a checklist is requested; keep row limits bounded.
3. Review auto-tagging, network/location/language settings, negative-keyword presence, enabled keyword counts, match-type mix, Quality Score distributions, device/geography differences and lost impression share. Treat optional RSA structure findings as creative review evidence, not proof of effectiveness.
4. Prioritize findings by business impact and evidence. Separate confirmed configuration facts from optimization hypotheses. Report incomplete keyword/ad distributions where capped; do not infer absence from a partial dataset. Use account currency and comparable periods.
5. Return an executive summary, ranked findings, recommended next actions, dates, scope, coverage, and actual or estimated credit use. No changes or automatic scheduling.

Example request: "Audit the structural health of my Google Ads account and give me a prioritized remediation checklist."
