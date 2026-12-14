---
name: linkedin-ads-performance-review
description: Compare LinkedIn Ads account, ad-set and creative performance across comparable dates, and investigate meaningful professional-demographic or delivery differences.
---

# LinkedIn Ads performance review

Read-only workflow using the authorized HireOtto LinkedIn Ads connector. Reuse a confirmed ad account and profile; otherwise list_linkedin_ad_accounts once and clarify an ambiguous target. Do not change campaign groups, ad sets, targeting, budgets or creatives.

## Workflow

1. Establish the requested date ranges, objective, conversion definition and currency. Default to two adjacent complete seven-day windows, allowing for reporting and conversion lag; disclose exact dates.
2. Run get_linkedin_ads_report for each period using the same level, filters, metrics and pivots. Use level="ad_set" with pivots=["CAMPAIGN"] for ad-set comparisons; level="creative" with pivots=["CREATIVE"] for creative analysis. For account totals use level="account" with pivots=["ACCOUNT"]. Use summary output with bounded limits. Default metrics include impressions, clicks, landingPageClicks, costInLocalCurrency, externalWebsiteConversions and totalEngagements. Each successful report costs an estimated 5 credits.
3. Compare by stable entity identifier; use ratios of totals rather than averaging row-level CTR, CPC or CPA. Mark undefined rates, conversion lag, missing rows and low samples. Distinguish no activity from errors and privacy suppression.
4. If a meaningful finding warrants more investigation, use at most two additional reports for targeted creative or professional-demographic breakdowns. Choose supported pivots and compatible metrics; do not infer individual viewers or sum overlapping/non-comparable aggregates. Keep the default review to four reports (20 estimated reporting credits), excluding necessary account discovery.
5. Return a compact KPI comparison and ranked opportunities with evidence, exact dates, coverage and credit use. Distinguish observations from hypotheses; propose changes for review but do not execute them.

Example request: "Compare LinkedIn Ads ad-set performance this week versus last week and tell me which creatives deserve a closer look."
