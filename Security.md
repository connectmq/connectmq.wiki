# Security

Encryption, authentication, access control and isolation are part of every ConnectMQ broker — on every plan, including Serverless (Free). These are the layers you would otherwise have to build into a self-hosted broker yourself.

## Encryption in transit

- Connect over **MQTT/TLS (port 8883)** or **secure WebSocket (port 8084)** so credentials and payloads are never sent in clear text.
- Plain TCP (1883) and WebSocket (8083) are for quick local tests only.
- Keep certificate and hostname verification enabled in your clients (see [[Connecting Clients#tls|Connecting-Clients#tls]]).

## Authentication

- Every client identifies itself with a **username and password**.
- Give **each device or service its own credentials**. If one device is lost or compromised, revoke its credentials without rotating the whole fleet.
- Never put secrets in topic names or client IDs — they appear in logs and dashboards.
- Keep passwords out of source control: load them from environment variables or a secrets store.

## Per-topic access control

Publish and subscribe rights can be granted **per topic**, so each client can only do what it needs. A compromised device then affects only itself.

Typical setup:

| Client | Publish | Subscribe |
| --- | --- | --- |
| Sensor `sensor-1` | `devices/sensor-1/telemetry` | `devices/sensor-1/commands` |
| Dashboard | — | `devices/+/telemetry` |
| Backend | `devices/+/commands` | `devices/+/telemetry` |

Design your topic tree so that permissions follow it — for example one branch per device — see [[Topic Design and ISA-95]].

## Isolation

- Each customer gets a **private broker instance**.
- Unlike public test brokers, **no other tenant can subscribe to your topics** or publish into them.
- Dedicated and BYOC plans run on an isolated cluster or in your own cloud account (see [[Plans and Limits]]).

## Security checklist

- [ ] All production clients use port **8883** (or **8084** in browsers)
- [ ] Certificate and hostname verification are **on**
- [ ] **One credential per device or service**
- [ ] Passwords are **not in source control**
- [ ] Each client may only publish / subscribe to **its own topics**
- [ ] No secrets or personal data in **topic names or client IDs**
- [ ] The free public broker is used **only for tests**, never for real data

More: [ConnectMQ security](https://connectmq.com/security/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=security)
