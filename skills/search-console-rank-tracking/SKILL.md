---
name: search-console-rank-tracking
description: Track the organic Google Search rankings of a specific page or URL over time using Search Console. Use for page-level keyword rankings, weekly SEO monitoring, ranking changes, and query performance comparisons.
---

# Search Console page rank tracking

Use existing HireOtto Search Console tools only. This is a read-only workflow: never change properties or sitemaps. It works for one-off and recurring reports; scheduling and persistent history belong to the host/client, not this skill.

## 1. Resolve the target

- Identify the exact canonical page URL and Search Console property. Reuse the user's previously confirmed property and profile if available. Otherwise call `search_console_resources(action="list_sites")` once and choose a matching property; ask only if ambiguous. Prefer an accessible domain property when appropriate. Do not silently change URL variants (host prefix, trailing slash, protocol).
- If the URL is unclear or no results are returned, check the requested URL and optionally use `inspect_url` to verify Google's canonical. Explain and obtain agreement before changing the tracked URL. Keep profile, URL and filters consistent across runs.
- Default to `web` search, all countries and all devices. Apply the user's requested country/device/keyword filters identically to both periods. Do not combine different search types or call multimodal/AI visibility ordinary web rankings.

## 2. Choose comparable dates and retrieve the page trend

- Default to two consecutive, non-overlapping 7-day windows in Pacific Time. Respect the user's requested duration or recurring cadence. Use explicit dates in every report.
- For ordinary page rank tracking (including "what changed this week?"), start with one daily page-level performance call spanning both periods plus a reporting-lag buffer. This supplies both the latest finalized cutoff and the daily page trend, without separate freshness or aggregate calls. Use the exact page filter, selected property/profile, search type and any requested country/device filters; set `dimensions=["date"]`, `aggregation_type="byPage"`, `data_state="all"`, `output_mode="summary"`, `start_row=0`, and an inline limit at least as large as the number of requested dates (within the tool limit). For a window of N days, request the last 2*N+7 calendar days inclusive, ending today in Pacific Time.
- Read `data.meta.data_completeness_metadata.firstIncompleteDate`. If present and valid, choose the latest finalized cutoff no later than the day before this boundary, the latest returned daily date and yesterday in Pacific Time. If absent or unusable, use the conservative fallback of three calendar days before today's Pacific date and disclose that the exact cutoff is unverified. Do not infer completeness from the absence of metadata or from zero/missing rows. Exclude rows after the chosen cutoff from the report.
- Form two equal, contiguous windows ending on the cutoff (inclusive). If the first call did not cover both windows, request the missing finalized date range only when needed. Use `data_state="final"` for the query reports in section 3.
- For explicitly supplied dates, honor the requested windows, warn about unequal lengths or known incomplete dates, and use finalized data; do not silently shift the dates. For page totals/trends, use one daily call across the requested span with `data_state="final"` and split rows by the actual windows. Avoid mixing dates from outside the windows into the totals.
- For strictly keyword-level or watchlist requests, skip the daily page report unless needed to answer the question or verify the latest finalized cutoff. Use the conservative three-day lag if no completeness check is needed. This keeps the routine keyword-only comparison to two calls.

For broad page monitoring, summarize each period from its returned daily rows: sum clicks and impressions, compute CTR as total clicks / total impressions, and compute average position as sum(daily position * daily impressions) / sum(daily impressions). Use this position only when all positive-impression rows have numeric positions; never average daily positions equally. Do not divide by zero or replace missing metrics with zero. Report missing dates or partial coverage honestly; omitted dates are not proof of zero traffic. If exact aggregate KPIs are needed and the daily data is insufficient, make finalized `dimensions=[]` calls for the requested windows. Do not use query-row subtotals as page totals. If filtering by keyword, label any such totals as keyword-filtered rather than whole-page KPIs.

## 3. Retrieve page-specific queries

Call `get_search_console_performance` once per period with these parameters (replace PROPERTY_ID and CANONICAL_PAGE_URL with the actual authorized property and exact page address; substitute the requested dates):

```json
{
  "site_url": "PROPERTY_ID",
  "start_date": "YYYY-MM-DD",
  "end_date": "YYYY-MM-DD",
  "dimensions": ["query"],
  "search_type": "web",
  "dimension_filter_groups": [{"groupType": "and", "filters": [{"dimension": "page", "operator": "equals", "expression": "CANONICAL_PAGE_URL"}]}],
  "aggregation_type": "byPage",
  "data_state": "final",
  "output_mode": "summary",
  "limit": 250,
  "start_row": 0
}
```

Add optional country/device filters to the same AND group. For multiple countries/devices use the documented `filterLists` shape. Pass `profile_id` if selected. Use the same settings in both periods except dates.

- Read `data.meta`, `data.rows` and `next_start_row` (in metadata). A full page may have more data; a null next offset means no further page indicated. If necessary, page using the returned offset, keeping all other settings fixed; stop on an empty page, repeated offset or repeated rows. Search Console sorts most results by clicks, not by impressions or position; do not label a partial set as the highest-impression queries overall.
- For broad reports or explicit export requests, prefer `summary_and_csv` with `export_limit=25000` and a modest inline limit. If the host can read the returned signed CSV, analyze its rows instead of repeatedly paging. Otherwise report the actual inline coverage and, if useful, fetch further summary pages. Never claim to have read an export that the host cannot access. CSV access expires; provide the export only when useful to the user.
- Keep routine recurring reports compact: normally three performance calls for broad page monitoring (one daily page report plus two query reports, 15 credits at current pricing), or two for keyword-only comparisons (10 credits), excluding property discovery, optional freshness checks, pagination and deeper investigation. Avoid extra calls when the data already answers the question. For large pages, make the scope/cost of further pagination clear and avoid unlimited retrieval. API row limits and anonymized queries mean even a complete returned dataset is not all searches.
- If the user wants specific keywords, use exact query filters or an appropriate escaped regex for a set of terms; retain the exact page filter. Keep each comparison's filters identical across periods. Whole-page totals must not be restricted to the keyword watchlist; label segmented totals clearly. Use the daily page report in section 2 rather than summing query rows.
- On API error or access denial, report it and resolve access if needed. Do not invent data or keep retrying. No rows is not an API failure.

## 4. Compare and report

Join the two datasets on exact query text (not row order). For common queries with numeric positions, calculate ranking improvement = previous average position minus current average position. Positive is improvement, negative is decline; lower position is better. Preserve precision for calculations and round only in the display.

Include current and prior average position, change, current/prior impressions, clicks and optionally CTR. If position is missing, do not treat it as zero or assign a rank. Label queries only present in one returned set as 'newly observed' or 'not observed this period'; privacy suppression, low volume, and row limits can cause missing rows. Never claim a missing query lost all rankings or traffic. Do not calculate a numeric delta when either period has no position.

Prioritize queries with meaningful impressions and changes. Default to a modest 10-impression threshold in either period for highlighted movers (not a filter on the collected data); adapt to low-volume sites and user preferences. Mark low-volume changes as noisy. Highlight relevant high-impression queries near positions 4–20 and potential page-one opportunities, without claiming fixed rank or guaranteed outcomes.

If a material change in a high-impression query is apparent, investigate further only if it would meaningfully improve the explanation. For example, one additional report with `dimensions=["date"]` and exact page and query filters across both periods can reveal whether a weekly change is persistent or concentrated in a few days. Relevant country/device segmentation may also help; keep the comparison scope consistent. Do not routinely run these extra calls, cannibalization checks, or content audits. Do not infer a cause from ranking or CTR data alone, especially on small samples.

Output:
1. Target URL, property, dates, search type, filters and coverage (rows retrieved in each period, any limits or incomplete data). State the observed or fallback finalized cutoff.
2. Short summary: major improvements, declines and opportunities, with evidence. For broad page monitoring, show both periods' page-level clicks, impressions, CTR and average position, plus any meaningful daily trend supported by the returned rows. A chart is optional. Distinguish page totals from query subtotals; do not imply fixed SERP pages from average position.
3. Compact query table sorted by relevant impact (impressions and meaningful movement), including previous/current position, improvement, impressions and clicks. For an explicit watchlist preserve every requested query, including those not observed.
4. Optional CSV exports and next actions if useful. Explain that Search Console position is an impression-based average, not a live SERP rank; geography, device and changing query mix affect it.

For a recurring report, keep the URL, scope, comparison window, thresholds and output columns consistent. Do not create a schedule unless explicitly requested and the host supports it. Do not claim to store history; users may save reports in their own preferred location.
