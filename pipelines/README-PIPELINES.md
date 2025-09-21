# Graylog Pipeline Rules Pack (ASA, UniFi, FortiGate)

This pack contains ready-to-paste **Pipeline Rules** that mirror the extractor packs and add:
- Routing by vendor
- Robust parsing (grok/kv) with fallbacks
- **Type coercion** for numbers/booleans
- **Normalization** into `asa.*`, `unifi.*`, `fg.*`
- Basic **enrichment** (flow strings, outcome/category, geo stub fields)
- Safe-guards to avoid polluting root

> ❗ **About “every possible entry”**  
> Vendor log formats evolve and vary by model/firmware/config. These rules cover the **most common** patterns and add a **fallback KV parser** so that additional key=value fields still land in a structured map. You can extend by copying a block and tightening the regex/grok + adds to coercions list.

## How to use
1. Graylog → **System → Pipelines** → **Manage rules**.
2. Create rules from each `*.rules` file (paste contents), save.
3. Create a Pipeline and add stages in order:
   - Stage 0: `00-detect-and-route`
   - Stage 1: vendor-specific (`10-asa`, `20-unifi`, `30-fortigate`)
   - Stage 2: `99-common-normalization`
4. Connect the pipeline to your Syslog input (or to Streams per vendor).
5. Optional: In **Index Sets → your index → Field Type Overrides**, set any special fields that need a specific type.

## Files
- `pipelines/00-detect-and-route.rules`
- `pipelines/10-asa.rules`
- `pipelines/20-unifi.rules`
- `pipelines/30-fortigate.rules`
- `pipelines/99-common-normalization.rules`

## Notes
- The FortiGate stage uses a KV fallback parser, since FortiGate logs are strongly key=value.  
- If you already used Extractors for the same input, disable overlapping ones or attach Pipelines to a Stream that receives raw vendor logs to avoid double parsing.
