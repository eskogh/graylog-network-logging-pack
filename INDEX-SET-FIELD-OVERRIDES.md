# Index Set Field Overrides (recommended)

Apply these in **System → Indices → Index sets → (your index set) → Field type overrides**.
If a field already exists with the wrong type, rotate the index or create a new index set and re-route.

## Cisco ASA (`asa.*`)

| Field                 | Type   | Notes                         |
|-----------------------|--------|-------------------------------|
| asa.message_id        | long   | Message ID (e.g., 302013)     |
| asa.severity          | long   | ASA numeric severity          |
| asa.src.port          | long   |                               |
| asa.dst.port          | long   |                               |
| asa.conn.id           | long   |                               |
| asa.conn.bytes        | long   |                               |
| asa.icmp.type         | long   |                               |
| asa.icmp.code         | long   |                               |
| asa.nat.src.port      | long   |                               |
| asa.nat.dst.port      | long   |                               |
| asa.conn.duration     | keyword| keep as string (e.g. 0:00:05) |

IP/host fields remain `keyword` (or `ip` if you prefer strictly IPv4). If you only ingest IPs, you may set to `ip`:
- `asa.src.ip`, `asa.dst.ip`, `asa.nat.src.ip`, `asa.nat.dst.ip`

## UniFi (`unifi.*`)

| Field                  | Type | Notes |
|------------------------|------|-------|
| unifi.src.port         | long |       |
| unifi.dst.port         | long |       |
| unifi.len              | long |       |
| unifi.alert.priority   | long |       |
| unifi.proto            | keyword | protocol name |

IP fields can be `ip` if you confirm no hostnames appear.

## FortiGate (`fg.*`)

Most FortiGate logs are key=value and already strings. Promote numerics:

| Field         | Type | Notes |
|---------------|------|-------|
| fg.srcport    | long |       |
| fg.dstport    | long |       |
| fg.proto      | long | IANA protocol number |
| fg.policyid   | long |       |
| fg.sessionid  | long |       |
| fg.sentbyte   | long |       |
| fg.rcvdbyte   | long |       |

Common strings keep as `keyword`:
- `fg.type`, `fg.subtype`, `fg.action`, `fg.service`, `fg.severity`, `fg.status`, `fg.user`, `fg.devname`, `fg.devid`

Optional `ip` mapping (if you never see hostnames):
- `fg.srcip`, `fg.dstip`

## Generic ECS-style helpers

| Field            | Type    | Notes |
|------------------|---------|-------|
| event.module     | keyword | cisco_asa / unifi / fortigate |
| event.category   | keyword | network |
| event.outcome    | keyword | success / failure / unknown |
| network.flow     | keyword | "ip:port->ip:port" |
| fg.flow          | keyword | same format for FortiGate |

---

## JSON payload for Graylog's Overrides API (example)

When using Graylog's API, you can POST a list like this to your index set overrides endpoint.
Adjust to your index set ID and include/exclude fields as needed.

```json
[
  {"field":"asa.message_id","type":"long"},
  {"field":"asa.severity","type":"long"},
  {"field":"asa.src.port","type":"long"},
  {"field":"asa.dst.port","type":"long"},
  {"field":"asa.conn.id","type":"long"},
  {"field":"asa.conn.bytes","type":"long"},
  {"field":"asa.icmp.type","type":"long"},
  {"field":"asa.icmp.code","type":"long"},

  {"field":"unifi.src.port","type":"long"},
  {"field":"unifi.dst.port","type":"long"},
  {"field":"unifi.len","type":"long"},
  {"field":"unifi.alert.priority","type":"long"},

  {"field":"fg.srcport","type":"long"},
  {"field":"fg.dstport","type":"long"},
  {"field":"fg.proto","type":"long"},
  {"field":"fg.policyid","type":"long"},
  {"field":"fg.sessionid","type":"long"},
  {"field":"fg.sentbyte","type":"long"},
  {"field":"fg.rcvdbyte","type":"long"},

  {"field":"event.module","type":"keyword"},
  {"field":"event.category","type":"keyword"},
  {"field":"event.outcome","type":"keyword"},
  {"field":"network.flow","type":"keyword"},
  {"field":"fg.flow","type":"keyword"}
]
```
