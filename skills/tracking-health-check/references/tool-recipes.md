# Current tool recipes

GTM: scan_website_tracking(url, max_pages, additional_urls) costs 1 per submitted page including failures; lookup_gtm_container(tag_id=... or destination_id=...) costs 1; list_gtm_accounts and list_gtm_containers cost 1 each. get_gtm_container_inventory(account_id, container_id, source="live", output_mode="summary") costs 10 default or 2 per explicit section capped at 10. Workspace/version requires explicit corresponding ID; no implicit fallback. get_gtm_resource costs 1; get_gtm_container_configuration costs 1 per section (container/destinations/environments/snippet); get_gtm_workspace_status costs 2; list_gtm_versions costs 1 per mode component; compare_gtm_configurations costs 10. Use coverage and actual returned results, not assumed complete rows.

GA4: get_ga4_property_configuration(property_id, sections=["data_streams","key_events","google_ads_links"]) costs 2. run_ga4_report(property_id, request_json, output_mode="summary") costs 5. Example request_json:
```json
{"dateRanges":[{"startDate":"90daysAgo","endDate":"yesterday"}],"dimensions":[{"name":"eventName"}],"metrics":[{"name":"eventCount"},{"name":"keyEvents"}],"orderBys":[{"metric":{"metricName":"eventCount"},"desc":true}]}
```
Use requested dates, filters and coverage. No activity does not prove broken tracking.

Ads: account_review(action="review_conversion_tracking_setup", customer_id=...) costs 3. get_performance_report(action="get_conversion_actions", customer_id=..., date_range={"start_date":"YYYY-MM-DD","end_date":"YYYY-MM-DD"}, output_mode="summary", limit=100) costs 5. Use dedicated action first, inspect fields and coverage; a null/failed wrapper is not evidence of no conversions. If necessary and entitled (Agency only), use get_performance_report(action="run_gaql", customer_id=..., date_range=null, query=..., output_mode="summary") with explicit calendar dates in query and read-only SELECT; do not bypass entitlement. Verify actual fields and compatibility before interpreting. If no usable read exists mark unassessed. Keep configuration and activity separate; attribution, counting, date basis and lag affect comparisons. No write tools in audits.
