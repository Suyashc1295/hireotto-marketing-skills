# HireOtto Marketing Skills

Free marketers to think, not click.

Nine practical marketing workflows for Claude, powered by [HireOtto](https://hireotto.com). Review paid-media performance, organic search, analytics and measurement using live data from your authorized accounts.

## Skills

| Skill | What it does | Connector |
| --- | --- | --- |
| [Google Ads daily operations](skills/google-ads-daily-ops/SKILL.md) | Detect delivery issues and budget pacing exceptions | Google Ads |
| [Google Ads weekly optimization](skills/google-ads-weekly-optimization/SKILL.md) | Prioritize search-term, keyword, bidding and creative opportunities | Google Ads |
| [Google Ads account health](skills/google-ads-account-health/SKILL.md) | Review structure, settings, Quality Score and visibility | Google Ads |
| [LinkedIn Ads performance review](skills/linkedin-ads-performance-review/SKILL.md) | Compare campaign performance and audience or creative evidence | LinkedIn Ads |
| [GA4 performance review](skills/ga4-performance-review/SKILL.md) | Compare acquisition, engagement and key events | GA4 |
| [Search Console rank tracking](skills/search-console-rank-tracking/SKILL.md) | Track page-level organic query performance and ranking changes | Google Ads / Search Console |
| [Conversion tracking validator](skills/conversion-tracking-validator/SKILL.md) | Reconcile conversion configuration and activity | GA4, Google Ads, GTM as relevant |
| [Tracking health check](skills/tracking-health-check/SKILL.md) | Review website tracking and tag wiring | GTM, optional GA4/Google Ads |
| [GTM tracking implementation](skills/gtm-tracking-implementation/SKILL.md) | Plan or implement explicitly requested changes in an unpublished workspace | GTM |

## Connections

The plugin references four hosted MCP endpoints, covering five marketing platforms. Connect only the services required for your task.

| Connector | Endpoint |
| --- | --- |
| Google Ads and Search Console | https://googleads.hireotto.com/mcp |
| LinkedIn Ads | https://linkedinads.hireotto.com/mcp |
| Google Analytics 4 | https://ga4.hireotto.com/mcp |
| Google Tag Manager | https://tagmanager.hireotto.com/mcp |

1. Add the plugin in a compatible Claude client. Directory availability depends on Anthropic's review; you can also install or test the repository in a compatible development environment.
2. Sign in to HireOtto through the connector's OAuth flow.
3. Authorize the relevant Google or LinkedIn account through HireOtto. You need appropriate permissions for the accounts, properties or containers you want to access.
4. Ask a question in natural language. No developer API keys, local MCP server, or terminal setup are required for hosted connector use.

An active HireOtto trial or subscription and applicable plan entitlements are required. Connector calls may consume credits. See [pricing](https://hireotto.com/pricing) and the [quickstart](https://docs.hireotto.com/quickstart).

## Example requests

- "Check yesterday's Google Ads delivery and budget pacing."
- "Run a weekly optimization review and prioritize wasted search spend."
- "Audit my Google Ads account structure and conversion settings."
- "Compare LinkedIn Ads ad-set performance against the previous week."
- "Review the last four weeks of GA4 acquisition and key events."
- "Track organic rankings for my product page this week."
- "Check whether GA4, Google Ads and GTM measure the same lead conversion."
- "Audit my live GTM container for missing or miswired tracking."
- "Plan tracking for successful demo bookings in a new unpublished GTM workspace."

## Data and safety

This repository contains Markdown skill instructions, a static JSON template and connector configuration. It contains no executable scripts, hooks, telemetry code, credentials, or hosted backend implementation. The plugin itself makes no independent network requests. Claude uses the configured remote HireOtto connectors to perform requested tasks; those services communicate with the applicable Google and LinkedIn APIs. Their normal authentication, authorization, usage metering, logging and temporary reporting export behavior apply.

The review and audit skills are read-only with respect to advertising and analytics configuration. The GTM implementation skill supports explicitly requested draft changes when permissions and entitlements allow; it does not publish a container or automatically execute rollback. Plan-only requests do not mutate state. The underlying connectors also support other operations that users may explicitly request; use the applicable host permissions and review consequential changes before applying them. No skill transfers funds or serves advertisements to Claude users.

If a connection is unavailable, use the relevant available data and report the limitation. Do not bypass permissions, invent account identifiers or automatically expand the task. For authentication errors, verify the relevant account connection and consult the documentation. Contact support for persistent failures.

## Support and policies

- [HireOtto](https://hireotto.com)
- [Documentation](https://docs.hireotto.com/quickstart)
- [Support and security concerns](https://hireotto.com/contact)
- [Privacy policy](https://hireotto.com/privacy-policy)
- [Terms of use](https://hireotto.com/terms)

## License and maintenance

The files in this plugin repository are distributed under the MIT license. This does not grant rights to HireOtto's hosted service, proprietary backend, trademarks, or third-party platform data. The hosted service remains subject to the applicable service terms.

The bundled skills are maintained as release snapshots of HireOtto's workflows; they are not automatically synchronized with the remote MCP skill resources. The manifest version should be incremented when the bundle changes.
