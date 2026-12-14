---
name: ga4-performance-review
description: Review GA4 website and marketing performance across comparable periods, identify acquisition and conversion changes, and investigate meaningful drivers using native batch reporting. Use for weekly or monthly GA4 performance reviews and traffic or key-event trend analysis.
---

# GA4 performance review

Read-only workflow using existing HireOtto GA4 tools. Never modify configuration. Scheduling and persistent history belong to the host. If only a narrow question is asked, use only the reports necessary to answer it.

**Default scope and stopping rule (apply throughout):** A general weekly or monthly GA4 performance review is a bounded GA4-only review, not a full audit. Start with the two baseline reports in section 2 (10 credits), then stop if they answer the question. If a material finding needs clarification, retrieve at most two additional constituent reports (5 credits each). The default ceiling is four constituent reports / 20 reporting credits for the entire review, not per batch or per anomaly. Count every constituent report, including standalone reports, retries, additional offset requests and separate-period fallback reports; internal pagination within one report tool call is not a separate HireOtto charge. Do not reset the budget when switching tools or investigating a new finding. Narrow questions may need fewer calls.

Use at most one property configuration inspection (2 credits) when needed to establish timezone or investigate a material measurement anomaly; reuse its results for both purposes. Discovery and essential metadata/compatibility checks are additional to the reporting ceiling; avoid them when the information is already known. If known remaining credits are insufficient, reduce scope rather than retrying or bypassing limits. Explain what could not be covered.

If the review reaches its budget or additional investigations would materially expand scope, return the useful findings already supported, explain the unresolved question and propose the next specific reports with an estimated incremental cost. Continue beyond the default budget only when the user explicitly requests a deeper investigation or approves the proposed extension. For an explicitly requested extended review, prioritize the requested question, set a reasonable bounded plan and stop when sufficient evidence is available. A large anomaly by itself does not authorize unlimited calls.

Do not call Search Console, Google Ads, GTM, CRM, backend, CDN or any other connector as part of the default GA4 review. Recommend cross-platform follow-ups when useful, but execute them only when the user's request expressly covers those sources or the user approves the extension. A request to explain GA4 performance or what drove a change is not, by itself, authorization to broaden the platform scope. Keep periods, scope, definitions and limitations explicit when cross-platform work is authorized. These are workflow instructions, not server-enforced credit limits.

## 1. Resolve property and comparison

Reuse a confirmed property ID and connected profile; otherwise list_ga4_accounts_properties once and ask only if ambiguous. Never mix properties or profiles. Respect requested dates, filters and business KPIs. For a general weekly review, use two consecutive nonoverlapping seven-day windows ending three calendar days before today in the property's timezone; for monthly review default to two consecutive 28-day windows unless calendar months are requested. Use explicit ISO dates and equal weekday coverage where possible. If timezone is unknown, obtain it from existing context or the single optional property configuration inspection when needed; otherwise disclose the timezone assumption. Reuse that inspection later rather than calling it again. The three-day lag is a conservative heuristic, not a guarantee of finalized data. For explicit dates honor the request and flag recent or unequal windows. Do not silently shift them.

## 2. Baseline: one native batch, two reports

Call run_ga4_advanced_report with property_id, profile_id if needed, report_type="core", output_mode="summary", max_rows=200 and inline_limit=200. Supply requests_json with two native requests, using the SAME two named dateRanges (current, previous) in both. Substitute actual dates below; dates are illustrative only.

```json
[
  {
    "dateRanges": [{"startDate":"2026-11-24","endDate":"2026-11-30","name":"current"},{"startDate":"2026-11-17","endDate":"2026-11-23","name":"previous"}],
    "dimensions": [],
    "metrics": [{"name":"sessions"},{"name":"activeUsers"},{"name":"engagedSessions"},{"name":"keyEvents"},{"name":"sessionKeyEventRate"}]
  },
  {
    "dateRanges": [{"startDate":"2026-11-24","endDate":"2026-11-30","name":"current"},{"startDate":"2026-11-17","endDate":"2026-11-23","name":"previous"}],
    "dimensions": [{"name":"sessionDefaultChannelGroup"}],
    "metrics": [{"name":"sessions"},{"name":"activeUsers"},{"name":"engagedSessions"},{"name":"keyEvents"},{"name":"sessionKeyEventRate"}],
    "orderBys": [{"metric":{"metricName":"sessions"},"desc":true}]
  }
]
```

Use native dateRange labels returned by Google to separate periods, not row order. Inspect dimension headers and rows to identify the labels. If labels are absent or ambiguous, use separate single-period requests for the affected reports only within the remaining report budget. If a reliable comparison cannot be completed within the budget, report the limitation and propose the additional calls instead of silently exceeding it; never guess which period a row belongs to. Do not sum periods. For ecommerce add totalRevenue or transactions when relevant and compatible; report currency from metadata. For a specific conversion, use documented key-event-specific metrics discovered via metadata, or a separate eventName breakdown with keyEvents/eventCount; do not apply an eventName filter to whole-site session denominators. All reports must use equivalent requested scope filters; label totals as scoped if filtered. If a filter changes metric semantics or is incompatible, explain and separate the report. Use get_ga4_metadata or check_ga4_compatibility only when necessary for unfamiliar fields. If batch unavailable, use run_ga4_report for equivalent requests.

Two constituent reports cost 10 credits (one MCP call), excluding discovery/configuration/metadata and optional drilldowns. Batching saves round trips, not per-report credits. Avoid CSV by default. If a report is truncated, inspect row_count, returned_rows, inline_row_count, next_offset and quality metadata. Retrieve additional pages only if necessary for the question and within the remaining report budget; use stable ordering and identical filters. An explicit additional offset request counts as another constituent report. For large exports request CSV only when useful; never claim to inspect an inaccessible signed file. Do not treat incomplete channel coverage as exhaustive.

## 3. Interpret correctly

For missing GA4 dimension values, use native `emptyFilter: {}` inside the dimension filter; wrap in `notExpression` to exclude them. Recognize both `(not set)` and empty strings as possible missing-value labels. Preserve native labels in raw data; when comparing periods, group missing-value representations deliberately without confusing them with missing rows or zero metrics.

Use the dimensionless report for exact scope-level totals. Do not sum activeUsers across channels, dates or periods. Sessions and keyEvents have different meanings; keyEvents counts events, not unique converting sessions. sessionKeyEventRate is the fraction of sessions with a key event; display as a percent, not keyEvents/sessions. Engagement rate is engagedSessions/sessions; do not average row-level rates. Compare rates in percentage points and counts as absolute and relative changes. For zero prior denominators, give absolute change and mark relative change undefined. Missing rows are not proof of zero; distinguish absent, suppressed and observed zero. Use unrounded values for calculations. Do not call traffic acquisition (session scope) first-user acquisition or advertising attribution.

Review metadata for sampling, thresholding, data loss from other row, data truncation reasons, currency and timezone, and surface material limitations; absence of flags does not guarantee complete or finalized data. Check both periods and both reports. Do not invent unavailable data. A successful empty response is not an API error. On error/access denial, report the cause and do not blindly retry.

Join channels by exact dimension value and period. Highlight largest absolute changes in sessions and keyEvents; show both period values and rate changes. Avoid dramatic relative percentages on tiny bases; prioritize business impact and label small samples. Compare channel contribution to the overall delta only where additive metric and scope permit; do not force reconciliation across suppressed or incomplete rows. Distinguish association from causation.

## 4. Targeted investigation (optional)

If the baseline answers the question, stop. Otherwise choose the one or two highest-value drilldowns within the remaining four-report ceiling in the default scope, preferably in one native core batch if both are beta reports (5 credits each). Do not automatically chain further reports after this batch. Focus on the largest material change or the measurement issue that most affects interpretation. Examples: daily sessions/keyEvents for a material channel change; landingPage or sessionSourceMedium for an affected channel; sessionCampaignName for campaign changes; eventName and keyEvents to identify conversion mix. Keep both periods and relevant filters consistent. Use explicit row limits and inspect truncation. Do not run every breakdown routinely. Avoid high-cardinality or personal-data dimensions unless essential and authorized. For conversion attribution questions, use get_ga4_metadata(report_type="conversion") then run_ga4_report with documented conversionSpec and advertising fields; beta batch does not support conversionSpec. Keep attribution results separate from session-scope results; eligibility varies. Do not infer sequential funnels from aggregate event counts or diagnose tracking defects solely from a drop. State what additional evidence is needed.

For a suspected measurement issue, inspect the property configuration once if not already inspected, then distinguish configured key events, observed event counts and actual business outcomes. A low-value event marked as a key event can distort session key event rate and may affect engaged-session classification; it does not establish that all real visits converted or that no signups, activations or purchases occurred. Check the relevant event evidence before asserting a tracking defect. A traffic anomaly (short visits, unusual geography or browser concentration) may be consistent with automation, but GA4 alone cannot establish bot identity or reliably quantify human-only traffic. Identical event counts do not prove duplicate instrumentation; referral or organic traffic does not prove current search indexing. Present these as hypotheses with specific verification steps. Do not recommend blocking traffic solely on these signals.

## 5. Output

Give property, profile if relevant, dates, scope, timezone/lag assumption and any data limitations. Lead with two or three material findings. Provide a KPI table with current/prior values and absolute or relative changes, and a compact channel table prioritized by impact. Explain what the drilldowns actually support, separate hypotheses from observations, and recommend specific next actions or checks with rationale. Avoid generic recommendations, unsupported causal claims, or claims of stored history. Always report the number of reporting tool calls, constituent reports, optional discovery/configuration/metadata calls, any cross-platform calls and estimated credits based on actual executions (or verified charges where available). Distinguish the baseline from optional investigation. Do not claim exact billing reconciliation without before/after evidence. Explicitly state when the review stopped at its default scope or budget, what remains unresolved, and the most useful next investigation with estimated incremental cost if applicable. For recurring reviews keep scope and definitions stable unless the user requests changes. Do not schedule anything unless requested and supported by the host.
