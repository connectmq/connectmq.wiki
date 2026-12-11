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
| Clients (devices) | `GET /clients` · `GET /clients/summary` · `GET /clients/{clientId}` · `GET /clients/{clientId}/history` | [Clients](https://docs.connectmq.com/api/clients) |
| Topics | `GET /topics` · `GET /topics/detail` · `POST /topics` · `POST /topics/delete` · `PUT /topics/twin` | [Topics](https://docs.connectmq.com/api/topics) |
| Messages (MQTT) | `POST /messages/publish` · `POST /messages/read` · `GET /messages/stream` (SSE) | [Messages](https://docs.connectmq.com/api/messages) |
| Access control | `GET /acl` · `PUT /acl/settings` · `POST/PUT/DELETE /acl/rules` · `PUT /acl/rules/order` · `POST /acl/check` | [ACL](https://docs.connectmq.com/api/acl) |
| Alerts | `GET/POST/PUT/DELETE /alert-rules` · `GET /alerts` · `GET /alerts/wait` · `PUT /alerts/status` | [Alerts](https://docs.connectmq.com/api/alerts) |
| Notification channels | `GET/POST/PUT/DELETE /notification-channels` · secret · test | [Channels](https://docs.connectmq.com/api/notification-channels) |
| Webhooks | `GET/POST/PUT/DELETE /webhooks` · secret · test | [Webhooks](https://docs.connectmq.com/api/webhooks) |

## Webhooks

Webhook deliveries are signed: check the `X-ConnectMQ-Signature: t=<unix time>,v1=<hex>` header, where `v1` is HMAC-SHA256 of `"<t>.<raw body>"` with your webhook secret. See [Webhooks](https://docs.connectmq.com/api/webhooks) for event types and sample verification code.

## Limits and errors

- Rate limits per key and per IP; MQTT publish and read calls have their own, lower limit. A `429` response includes `Retry-After`.
- Errors are JSON: `{ "code": "…", "message": "…" }`, with `401` for a missing or invalid key and `403` when the key's scope or your role does not allow the call.
- Plan limits (message size, QoS, wildcard subscriptions and so on) apply as they do for your devices.
