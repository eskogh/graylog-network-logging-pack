# Graylog Extractor Packs (ASA, UniFi, FortiGate)

This bundle contains three JSON extractor packs designed for Graylog's *Manage Extractors* on a Syslog input.
Each pack normalizes common firewall / network logs into a nested target field:

- **Cisco ASA:** fields under `asa.*`
- **UniFi (UDM/USG/UniFi Network):** fields under `unifi.*`
- **FortiGate:** fields under `fg.*`

> **Note on coverage:** It is not practical to “fit every possible” log variant across vendors and versions.
> These packs cover the most common and stable messages (auth, conn build/teardown, denies/ACL, NAT, DHCP,
> IDS/IPS/highlights where format is consistent). Extend easily by copying the pattern style and adjusting
> `condition_value` (regex) for new message IDs or variants you encounter.

## Import
1. Graylog → **System → Inputs** → open your Syslog input → **Manage extractors** → **Import**.
2. Choose the corresponding JSON from this bundle.
3. Send a sample message and verify fields appear under `asa.*`, `unifi.*`, or `fg.*`.

## Design principles
- Anchor on vendor-specific tokens (e.g., `%ASA-` / `UDM:` / `FGT-` patterns) in **condition_value** to avoid over-matching.
- Use `target_field` (`asa`, `unifi`, `fg`) to keep root clean.
- Use `IPORHOST` for IPv4/IPv6 or DNS names; use `INT` for ports/IDs.
- Prefer **regex** conditions that are as specific as possible for performance.
- Keep `order` unique and spaced (10,20,30...) so you can insert in-between later.

## Testing (example ASA line)
```txt
%ASA-6-302013: Built inbound TCP connection 123 for inside:10.0.0.5/51515 (1.2.3.4/51515) to outside:93.184.216.34/443 (93.184.216.34/443)
```

## Extending
- Clone an existing block, change `title`, `condition_value`, and tweak the `grok_pattern` minimally.
- For very complex parsing, consider Graylog Pipelines for speed and maintainability.

## Files
- `cisco-asa-extractors.json`
- `unifi-extractors.json`
- `fortigate-extractors.json`
