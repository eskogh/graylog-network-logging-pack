# Graylog Network Logging Pack (Cisco ASA, UniFi, FortiGate)

This repository bundles **Graylog Extractors** and **Pipeline Rules** to parse and normalize logs from:
- Cisco **ASA** → fields under `asa.*`
- **UniFi** (UDM/USG/UniFi Network) → fields under `unifi.*`
- **FortiGate** → key=value parsed under `fg.*`

> Goal: get robust parsing out-of-the-box, good types for ES/OpenSearch, and easy extension.

---

## Contents

```
extractors/
  cisco-asa-extractors.json
  unifi-extractors.json
  fortigate-extractors.json

pipelines/
  README-PIPELINES.md
  pipelines/00-detect-and-route.rules
  pipelines/10-asa.rules
  pipelines/20-unifi.rules
  pipelines/30-fortigate.rules
  pipelines/99-common-normalization.rules

INDEX-SET-FIELD-OVERRIDES.md
LICENSE (MIT)
```

---

## Quick Install

### 1) Choose **extractors** *or* **pipelines** (don’t double-parse)
- **Extractors** are simple and live on the Input. Good for small setups.
- **Pipelines** are faster, more flexible, with type coercion and KV fallbacks (recommended).

### Option A — Install Pipelines (recommended)

1. Graylog → **System → Pipelines** → **Manage rules**.
2. Create rules from each file in `pipelines/pipelines/*.rules` (paste contents), **Save**.
3. Create a **Pipeline**, add stages in **this order**:
   - Stage **0**: attach rule `detect_vendor_and_tag` (from `00-detect-and-route.rules`)
   - Stage **1**: attach vendor rules (`10-asa.rules`, `20-unifi.rules`, `30-fortigate.rules`)
   - Stage **2**: attach `normalize_common_fields` (from `99-common-normalization.rules`)
4. **Connect** the Pipeline to your Syslog Input (or to Streams per vendor).
5. Send sample logs; verify fields under `asa.*`, `unifi.*`, `fg.*`.

### Option B — Install Extractors

1. Graylog → **System → Inputs** → open the Syslog input that receives the logs.
2. **Manage extractors** → **Import** → choose the JSON from `extractors/` for your vendor.
3. Send a sample log; verify the nested fields.

> **Tip:** If you attach both pipelines and extractors to the same messages, you will double-parse. Prefer pipelines, or scope extractors to a different Input/Stream.

---

## Elasticsearch/OpenSearch Field Type Overrides

To ensure correct indexing for dashboards/aggregations, set explicit types for known numeric fields.
See **`INDEX-SET-FIELD-OVERRIDES.md`** for a ready checklist of fields and suggestions.

**Graylog UI path:** *System → Indices → Index sets → (your index set) → Field type overrides*.

---

## Extending

- Duplicate an existing rule block, adjust `condition_value` (regex) and tweak the `grok_pattern` or KV list.
- Keep `target_field` per vendor to avoid polluting the root.
- Add new numeric fields to the overrides/coercions list to keep ES happy.

---

## Contributing

- Use sample lines (sanitize IPs) in PRs.
- Keep patterns anchored and conditions narrow to avoid false positives.


## License

This project is released under the **MIT License**. See `LICENSE`.
