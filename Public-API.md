# Public API

The ConnectMQ Public API lets your own code do what you do in the console: list devices and topics, publish and read MQTT messages, create credentials, manage access control and alert rules, wait for alerts and register webhooks. The [[AI Agents and MCP]] server uses the same API.

📖 Full reference: **[docs.connectmq.com/api](https://docs.connectmq.com/api/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=api)** · Interactive: [api.connectmq.com/docs](https://api.connectmq.com/docs)

| | |
| --- | --- |
| Base URL | `https://api.connectmq.com/v1` |
| Format | JSON (UTF-8), camelCase fields, UTC ISO 8601 times |
| Auth | `Authorization: Bearer cmqk_…` or `X-API-Key: cmqk_…` |
| OpenAPI 3 | [`https://api.connectmq.com/openapi/v1.json`](https://api.connectmq.com/openapi/v1.json) |

## API keys

Create a key in the [console](https://app.connectmq.com/): profile menu at the top right → **API keys & AI agents** → **Create key**.

- **Read only** keys can see account, usage, brokers, clients, topics, ACL, rules, alerts, channels and webhooks, and read live messages (`POST /messages/read`, `GET /messages/stream`).
- **Read and write** keys can also publish, create topics and alert rules, and acknowledge alerts. Credentials (including revealing a password), ACL, notification channels, webhooks, deleting topics and Digital Twin layout also need the **owner** or **admin** role.
- A key never has more rights than its user.
- Keys act on your workspace and on the brokers you already have. The API never creates brokers.

## Quick start

```bash
export CONNECTMQ_API_KEY=cmqk_your_key

# Who am I, which workspace and plan?
curl https://api.connectmq.com/v1/me -H "Authorization: Bearer $CONNECTMQ_API_KEY"

# Online devices
curl "https://api.connectmq.com/v1/clients?state=online" -H "Authorization: Bearer $CONNECTMQ_API_KEY"

# Publish a command
curl https://api.connectmq.com/v1/messages/publish \
  -H "Authorization: Bearer $CONNECTMQ_API_KEY" -H "Content-Type: application/json" \
  -d '{"topic":"acme/line1/press-08/cmd","json":{"action":"stop"},"qos":1}'
```

```python
import os, requests

api = requests.Session()
api.headers["Authorization"] = f"Bearer {os.environ['CONNECTMQ_API_KEY']}"
base = "https://api.connectmq.com/v1"

for c in api.get(f"{base}/clients", params={"state": "online"}).json():
    print(c["clientId"], c["ip"])

r = api.post(f"{base}/messages/read", json={"filter": "acme/#", "seconds": 5}).json()
for m in r["messages"]:
    print(m["topic"], m["payload"])
```

## Endpoints

| Area | Endpoints | Docs |
| --- | --- | --- |
| Account & usage | `GET /me` · `GET /usage` | [Account](https://docs.connectmq.com/api/account) |
| Brokers & credentials | `GET /brokers` · `GET /brokers/{id}` · `POST /brokers/{id}/credentials` · `GET …/credentials/{cid}/password` · `DELETE …/credentials/{cid}` | [Brokers](https://docs.connectmq.com/api/brokers) |
| Clients (devices) | `GET /clients` (`?state=online`, `?includeApi=true`) · `GET /clients/summary` · `GET /clients/{clientId}` · `GET /clients/{clientId}/history` | [Clients](https://docs.connectmq.com/api/clients) |
| Topics | `GET /topics` · `GET /topics/detail` · `POST /topics` · `POST /topics/delete` · `PUT /topics/twin` | [Topics](https://docs.connectmq.com/api/topics) |
| Topic insights | `GET /topics/insights` · `POST /topics/insights/apply` · `POST /topics/insights/dismiss` | [Topic insights](https://docs.connectmq.com/api/insights) |
| Messages (MQTT) | `POST /messages/publish` · `POST /messages/read` · `GET /messages/stream` (SSE) | [Messages](https://docs.connectmq.com/api/messages) |
| Access control | `GET /acl` · `PUT /acl/settings` · `POST/PUT/DELETE /acl/rules` · `PUT /acl/rules/order` · `POST /acl/check` | [ACL](https://docs.connectmq.com/api/acl) |
| Alerts | `GET/POST/PUT/DELETE /alert-rules` · `GET /alert-rules/tuning` · `GET /alerts` · `GET /alerts/wait` · `PUT /alerts/status` · `PUT /alerts/{id}/assignee` · `GET /alerts/{id}/context` · `PUT /alerts/{id}/resolution` | [Alerts](https://docs.connectmq.com/api/alerts) |
| Notification channels | `GET/POST/PUT/DELETE /notification-channels` · secret · test | [Channels](https://docs.connectmq.com/api/notification-channels) |
| Webhooks | `GET/POST/PUT/DELETE /webhooks` · secret · test | [Webhooks](https://docs.connectmq.com/api/webhooks) |

## How messages reach your broker

The API connects to your broker as an MQTT 5 client over TLS, with one of your workspace's credentials. Your ACL rules and plan limits apply as they do for any device.

| Call | Client ID | Connection |
| --- | --- | --- |
| `POST /messages/publish` | `<credential client ID>_api` | One shared connection per credential, reused for every publish. It closes after a minute without use. After the first call a publish takes about 0.1 s. |
| `POST /messages/read`, `GET /messages/stream` | `<credential client ID>_api-r1` (`-r2`, `-r3`… while several run at once) | One connection per call. The numbers are reused. |

These connections are not devices, so `GET /clients` and `GET /clients/summary` leave them out, like the console's own browser tabs. Add `includeApi=true` (or `includeConsole=true`) to see them. `remainingConnections` in the summary still counts them, because they use your plan's connection limit while they are open.

## Alerts

- Rules run on your broker. A new or changed rule takes effect **within about 30 seconds**, so wait that long before you send a test message.
- Conditions and message templates use fields of the JSON payload in braces, e.g. `{temperature} > 80` and `"{deviceId} is at {temperature} °C"`. The topic is not a template field; each alert carries it in its `topic` field.
- The cooldown allows at most one alert per topic in its window; later matches are counted in `suppressedCount`.
- `GET /alerts/wait?afterSeq=…` long-polls: it returns as soon as a newer alert is raised.
- `GET /alerts/{id}/context` returns what you need to investigate an alert: its rule, each value against the field's usual range (`assessment`: within, above or below the usual range), the rule's alerts in the last 24 hours and its outcomes in the last 30 days, the topic's latest messages and suggested next steps.
- `PUT /alerts/{id}/resolution` records the outcome, `resolved`, `false_positive`, `expected` or `needs_action`, with a note. Any write key can do it; the console shows it on the alert.
- `GET /alert-rules/tuning` returns better thresholds for threshold rules that keep raising false alarms, learned from those outcomes over the last 30 days: the new `conditions` (e.g. `{temperature} > 10`) would not have raised the false alarms, and every alert resolved as real would still fire. Apply one with `PUT /alert-rules/{id}`; the rule then drops out of the list. Only single comparisons such as `{field} > X` are tuned.

## Topic insights

- `GET /topics/insights` returns, per topic and numeric field, the usual range of the last 14 days, the latest 15 minutes, one row per day, the long-term normal (`longTerm`, from daily summaries kept for 12 months) and the suggested alert rule (`suggestedRule`). Filter with `topic`, `field` and `suggestionsOnly=true`.
- `POST /topics/insights/apply` creates the suggested rule of one field (owner or admin; counts towards the plan's rule limit). `POST /topics/insights/dismiss` hides the suggestion for the whole workspace, or shows it again with `"restore": true`.
- Every plan has it; the Free plan covers up to 10 fields.

## Webhooks

There are two kinds:

| | Notification channel | Event webhook |
| --- | --- | --- |
| Endpoints | `/notification-channels` | `/webhooks` |
| Receives | Alerts of the rules the channel is linked to | `alert.raised`, `client.connected`, `client.disconnected` for the whole workspace |

- Both POST JSON to a public `https://` URL and are signed: check `X-ConnectMQ-Signature: t=<unix time>,v1=<hex>`, where `v1` is HMAC-SHA256 of `"<t>.<raw body>"` with the secret. The secret is shown once and can be regenerated; the old one stops working at once.
- Both also send `X-ConnectMQ-Event` (the event type) and `X-ConnectMQ-Delivery` (a stable id, so you can drop repeats).
- `client.*` events are sent for devices only, not for console tabs or the API's own connections.
- `POST …/test` sends a signed test request and reports the HTTP status.

See [Webhooks](https://docs.connectmq.com/api/webhooks) and [Notification channels](https://docs.connectmq.com/api/notification-channels) for payloads and sample verification code.

## Limits and errors

- Rate limits per key and per IP; MQTT publish and read calls have their own, lower limit. A `429` response includes `Retry-After`.
- Errors are JSON: `{ "code": "…", "message": "…" }`, with `401` for a missing or invalid key and `403` when the key's scope or your role does not allow the call.
- Plan limits (message size, QoS, wildcard subscriptions and so on) apply as they do for your devices.
