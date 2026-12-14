# GTM JSON generation guide

Use the bundled template as a historical export entity-shape reference and container structure. Generate a new finalized JSON file for each client; do not present the template itself as ready to import.

## Required decisions

Before generating JSON, resolve:

1. Destination GTM account ID, container ID, and public ID.
2. GA4 Measurement ID.
3. Desired event names and exact success signals.
4. Whether each Ads conversion uses GA4 import or a direct Ads tag.
5. Direct Ads conversion ID and label when that route is chosen.
6. Required consent behavior and cross-domain needs.

If a primary form, booking, sign-up, or purchase success signal is unknown, stop at the blueprint. A click trigger is not a safe substitute for confirmed success.

## Adaptation rules

- Replace every `{{PLACEHOLDER}}` with its verified value.
- Set the destination account/container/public IDs and paths consistently.
- Use an ISO-8601 UTC export time.
- Clone event/trigger fragments as needed and allocate unique string IDs.
- Keep `firingTriggerId`, `blockingTriggerId`, and `parentFolderId` references valid.
- Remove optional Ads-direct entities when using GA4 import.
- Remove unused constant variables.
- Preserve GTM parameter objects and entity `type` values from the template.
- Do not include `fingerprint` or `tagManagerUrl` fields in generated entities.
- Use folders: `Core Setup`, `Primary Conversions`, and `Secondary Events` when relevant.

## Trigger choice

Prefer, in order:

1. A backend-confirmed/dataLayer custom event.
2. A unique success/thank-you page with deduplication protections.
3. A platform-specific success event that is documented and stable.
4. Validated form submission only when it reliably represents success.
5. Click triggers only for click outcomes such as phone, email, and file links.

For single-page apps, prefer a dataLayer event or history-aware implementation. Do not infer SPA success from the initial HTML.

## Ads route

For GA4 import:

- Generate the Google Tag and GA4 event tag.
- Omit the direct `awct` tag and its conversion-ID/label variables.
- Add the GA4 event to the manual GA4 key-event and Ads-import steps.

For direct Ads conversion tracking:

- Include the `awct` tag for the primary event.
- Include Conversion Linker.
- Populate conversion ID and label.
- Avoid also importing the same GA4 event as a primary conversion unless deliberate deduplication is documented.

## Validation checklist

Before delivery:

1. Parse the final file as JSON.
2. Search for unresolved generation placeholders matching `{{[A-Z0-9_]+}}` and require zero. Preserve valid GTM variable references such as `{{Click URL}}`, `{{Variable - GA4 Measurement ID}}`, and `{{_event}}`.
3. Require unique tag, trigger, variable, and folder IDs.
4. Require every reference to point to an existing entity or an intentionally documented GTM built-in/system trigger.
5. Require every primary blueprint row to map to one generated trigger and event tag, or to an explicit manual implementation step.
6. Ensure no direct Ads tag remains when the selected route is GA4 import.
7. State that import does not prove firing.

## User instructions

Tell the user to:

1. Open GTM and create a new workspace.
2. Choose **Admin -> Import Container**.
3. Select the generated JSON.
4. Choose the destination workspace and **Merge**, not Overwrite.
5. Review the entity diff and resolve naming conflicts.
6. Preview and test in Tag Assistant, verify GA4 DebugView, and check Ads diagnostics.
7. Publication is a separate user-managed operation; do not publish through this skill.
