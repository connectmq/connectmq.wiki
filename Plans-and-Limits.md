# Plans and Limits

Every plan uses standard MQTT 3.1.1 and MQTT 5, so you never change your code when you switch plans — typically only the connection details change.

## Compare plans

| | **Serverless (Free)** | **Serverless (Paid)** | **Dedicated** | **BYOC** |
| --- | --- | --- | --- | --- |
| Price | Free, no credit card | from $19 / month, pay as you go | from $149 / month | from $399 / month |
| Infrastructure | Shared cluster | Shared, auto-scaling cluster | Dedicated cluster | Your own cloud account (AWS, Azure, Hetzner) |
| Concurrent connections | 25 | 1,000 | Unlimited | Unlimited |
| Max message size | 256 KB | 1 MB | 20 MB | 20 MB |
| Monthly session minutes | 100,000 | 1,000,000 | Unlimited | Unlimited |
| MQTT 3.1.1 / 5, WebSocket, TLS | ✅ | ✅ | ✅ | ✅ |
| Username / password auth | ✅ | ✅ | ✅ | ✅ |
| Per-topic access control | ✅ | ✅ | ✅ | ✅ |
| Dashboard and topic monitor | ✅ | ✅ | ✅ | ✅ |
| Rules, alerts and notifications | ✅ | ✅ | ✅ | ✅ |
| ISA-95 workspace | ✅ | ✅ | ✅ | ✅ |
| Digital Twin | ✅ | ✅ | ✅ | ✅ |
| Simulator | — | — | ✅ | ✅ |
| Dedicated support | — | — | ✅ | ✅ |

Serverless (Paid) adds **QoS 2** and **shared subscriptions**. An **Enterprise / Self-Managed** option (on-premises, enterprise SLA support, custom integrations) is available with custom pricing. Prices are in USD, excluding applicable taxes.

Current prices and details: **[connectmq.com/pricing](https://connectmq.com/pricing/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=plans)**

## What the limits mean

- **Concurrent connections** — clients connected at the same time, across all of your credentials. Browser tabs of the dashboard count too.
- **Max message size** — the largest MQTT packet a client may publish.
- **Session minutes** — the sum of the connected time of all your clients in a month. One client connected for a full month uses about 43,200 minutes.

## When you reach a limit

The broker answers with the MQTT reason code **`0x97` Quota exceeded**:

| Situation | What happens |
| --- | --- |
| Too many concurrent connections, or no session minutes left | The new connection is refused (CONNACK `0x97`) |
| Session minutes run out while connected | The client is disconnected (DISCONNECT `0x97`) |
| A message is larger than the plan allows | The message is dropped; QoS 1 publishers get PUBACK `0x97` |

The dashboard shows your plan limits and remaining session minutes. See also [[Troubleshooting]].
