# Native entity recipes

Use existing tools; these are configuration fragments for create_gtm_entity, not full import files. Replace examples with verified user values. Never use sample IDs in actual writes. These shapes are based on validated GTM API entity examples. Direct API fixture tests used paused sample tags; that does not establish runtime firing, ecommerce coverage or all parameter combinations. Keep paused state intentional for the requested configuration. Use real returned trigger IDs. For new or unfamiliar parameters prefer inspected known-good native configuration and server validation; don't guess codes.

Custom event trigger:
```json
{"name":"Booking completed","type":"customEvent","customEventFilter":[{"type":"equals","parameter":[{"type":"template","key":"arg0","value":"{{_event}}"},{"type":"template","key":"arg1","value":"demo_booked"}]}]}
```

Data layer variable (example key):
```json
{"name":"DLV - transaction_id","type":"v","parameter":[{"type":"template","key":"name","value":"transaction_id"},{"type":"integer","key":"dataLayerVersion","value":"2"},{"type":"boolean","key":"setDefaultValue","value":"false"}]}
```

Google tag (verify appropriate initialization and consent sequencing):
```json
{"name":"Google tag","type":"googtag","parameter":[{"type":"template","key":"tagId","value":"G-0000000000"}],"paused":true,"firingTriggerId":["2147479573"]}
```

GA4 event (replace example measurement ID and trigger ID):
```json
{"name":"GA4 - generate_lead","type":"gaawe","parameter":[{"type":"template","key":"measurementIdOverride","value":"G-0000000000"},{"type":"template","key":"eventName","value":"generate_lead"}],"paused":true,"firingTriggerId":["123"]}
```

Ads conversion (replace example conversion ID, label and trigger ID):
```json
{"name":"Ads - confirmed lead","type":"awct","parameter":[{"type":"template","key":"conversionId","value":"123456789"},{"type":"template","key":"conversionLabel","value":"EXAMPLE_ONLY"}],"paused":true,"firingTriggerId":["123"]}
```

Conversion Linker (verify existing linker, consent and cross-domain requirements; example trigger):
```json
{"name":"Conversion Linker","type":"gclidw","paused":true,"firingTriggerId":["123"]}
```

Filtered pageview (fixture shape, not a sufficient success condition):
```json
{"name":"Filtered pageview","type":"pageview","filter":[{"type":"equals","parameter":[{"type":"template","key":"arg0","value":"{{Page Hostname}}"},{"type":"template","key":"arg1","value":"example.invalid"}]}]}
```
Add precise verified success-path condition, deduplication and necessary built-ins before using as a conversion signal.

Lookup and regex table variables use type smm or remm, parameter input (template), map (list of map entries containing template key and value), setDefaultValue (boolean string). Example:
```json
{"name":"Hostname lookup","type":"smm","parameter":[{"type":"template","key":"input","value":"{{Page Hostname}}"},{"type":"list","key":"map","list":[{"type":"map","map":[{"type":"template","key":"key","value":"example.invalid"},{"type":"template","key":"value","value":"test"}]}]},{"type":"boolean","key":"setDefaultValue","value":"false"}]}
```

Native scalar parameter values are strings, including integer and boolean values; maps/lists use nested parameter objects. Use explicit entity_type and do not include export metadata, invented IDs, path or fingerprint in configuration. Fingerprint is a separate update argument. Verify built-in and named variable references and destination IDs.

GA4 event parameter example verified by reading a saved draft tag. Add this object once to the gaawe tag parameter array after verifying the variable exists in this workspace. If the table exists, merge by parameter name and preserve unrelated entries. Replace the example name and variable together.

```json
{"type":"list","key":"eventSettingsTable","list":[{"type":"map","map":[{"type":"template","key":"parameter","value":"demo_type"},{"type":"template","key":"parameterValue","value":"{{DLV - demo_type}}"}]}]}
```

Read back the stored mapping. This verifies the configuration shape only. Runtime values and event receipt require separate QA.

Lead/purchase planning: for purchase confirm success event, transaction_id, value/currency and items mapping where needed; prefer known-good inspected native parameter configuration. Do not claim ecommerce parameter combinations tested by the simple event fixtures. For GA4 import omit direct primary Ads tag for the same outcome; for direct Ads verify ID/label, linker and primary treatment. Never send sensitive personal data or invent enhanced-conversion mappings. Unknown native types, executable code, custom templates and server container mutations are outside initial scope. Server supported allowlists are broader than these tested recipes; use current tool diagnostics and do not bypass validators.
