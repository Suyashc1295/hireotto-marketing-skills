# Reconciliation and output

## Desired blueprint schema

Create one row per intended business action:

| Field | Meaning |
|---|---|
| `business_action` | Human-readable outcome, such as successful account creation |
| `success_condition` | Exact condition that proves success |
| `ga4_event` | Recommended event name |
| `parameters` | Required and useful parameters |
| `ads_treatment` | Primary, secondary, or do not import |
| `implementation_signal` | dataLayer/backend event, success page, validated form submit, or link click |
| `deduplication` | Transaction/event ID rule when needed |
| `confidence` | High, medium, or low based on implementation specificity |

## Goal-to-platform matrix

Create one row per desired or existing event:

| Column | Contents |
|---|---|
| Goal/action | Business outcome |
| Website evidence | Page/element/provider found, supplied by user, or not observable statically |
| GTM live | Tag, trigger, important parameters, folder, consent state |
| GA4 | Event count/window, key-event status, Measurement ID |
| Google Ads | Action, origin, primary status, category, activity/window |
| Verdict | `active`, `inactive_or_unverified`, `missing`, `mismatch`, `needs_live_qa`, or `not_assessed` |
| Fix | Smallest concrete next step |

Do not collapse a chain into “tracked” when an intermediate layer is absent. For example, a GA4 event with activity but no Ads import is active in GA4 and missing in Ads.

## Severity

- **Blocking:** The primary business goal cannot be measured or sent to the intended bidding platform; a live/supplied container mismatch; or production points to the wrong property/account.
- **High:** A primary event is configured incorrectly, duplicated structurally, or optimized as the wrong goal.
- **Medium:** Secondary events, naming/category issues, inactive configurations, consent review, or ambiguous trigger success conditions.
- **Low:** Cleanup, documentation, folders, and naming improvements that do not change measurement integrity.
- **Manual QA:** A question that configuration and aggregate activity cannot settle.

## Primary and secondary guidance

Use primary treatment for outcomes the advertiser genuinely wants bidding to optimize toward. Common examples: confirmed lead, completed booking, successful sign-up, and paid purchase.

Use secondary or GA4-only treatment for engagement signals such as email clicks, downloads, pricing views, generic button clicks, scroll depth, and time on site unless the user provides a business-specific reason.

Do not mark `page_view`, `user_engagement`, or a form start as primary merely because activity exists.

## Readiness labels

- **Configuration ready, runtime unverified:** Evidence supports the intended configuration in assessed layers; runtime QA is still required unless separately observed. Do not claim production readiness from static configuration alone.
- **Ready after fixes:** The design is sound and gaps are bounded, but one or more primary links are missing or inactive.
- **Not ready:** The primary goal is absent, points to the wrong systems, or cannot yet be implemented safely because the success condition is unknown.

## Output outline

```markdown
## Tracking Health Check - [Client]

**Readiness:** [Configuration ready, runtime unverified / Ready after fixes / Not ready / Not assessed]
**Audit window:** [dates]
**Scope:** [URL, GTM, GA4, Ads IDs]
**Confidence:** [High/Medium/Low with reason]

### Executive conclusion
[What can and cannot be trusted now]

### Installed vs expected
| Layer | Found | Expected | Status |

### Goal-to-platform reconciliation
| Goal/action | Website | Live GTM | GA4 | Google Ads | Verdict | Fix |

### Prioritized findings
| Severity | Finding | Evidence | Action |

### Recommended blueprint
| Business action | Success condition | GA4 event + parameters | Ads treatment | Implementation |

### Implementation plan
#### Website/dataLayer
#### GTM
#### GA4
#### Google Ads

### Requested scope coverage
| Deliverable | Covered | Limitation |

### Post-implementation QA
[User-assisted checks in Tag Assistant, DebugView, Ads diagnostics, and real forms/payments]
```

## Rerun comparison

Use a stable key such as normalized `business_action + ga4_event`. Return:

| State | Meaning |
|---|---|
| `resolved` | Prior issue now passes |
| `new` | Issue did not exist previously |
| `regressed` | A prior passing row now fails or becomes unverified |
| `unchanged` | Same material status |
| `not_retested` | Evidence unavailable in this run |

Keep audit dates and identifiers in every rerun so agencies can distinguish setup changes from reporting-window changes.
