# Plans and Limits

Every plan uses standard MQTT 3.1.1 and MQTT 5, so you never change your code when you switch plans — typically only the connection details change.

## Compare plans

| | **Free** | **Basic** | **Scale** |
| --- | --- | --- | --- |
| Price | $0, no credit card | $39 / month | $199 / month |
| Session minutes | 10,000 in total (one-time) | 1,000,000 / month | 10,000,000 / month |
| Traffic (fair use) | 100 MB in total, in + out (one-time) | 5 GB in / 15 GB out per month | 25 GB in / 50 GB out per month |
| Concurrent connections | 5 | 100 | 1,000 |
| Max message size | 256 KB | 256 KB | 256 KB |
| New connections per second | 5 | 10 | 50 |
| Messages per second per client | 20 | 50 | 100 |
| Subscriptions per client | 20 | 50 | 100 |
| Retained messages | 100 | 1,000 | 10,000 |
| Persistent sessions (offline queue) | 1 hour, 100 messages | 2 hours, 1,000 messages | 24 hours, 5,000 messages |
| MQTT 3.1.1 / 5, WebSocket, TLS | ✅ | ✅ | ✅ |
| QoS 0, 1 and 2 | ✅ | ✅ | ✅ |
| Username / password auth | ✅ | ✅ | ✅ |
| Wildcard subscriptions | ✅ | ✅ | ✅ |
| Shared subscriptions | — | ✅ | ✅ |
| Per-topic access control | — | ✅ | ✅ |
| Client certificates (mTLS) | — | ✅ | ✅ |
| ConnectMQ Edge (PLC, Modbus, OPC UA) | — | ✅ | ✅ |
| Dashboard and topic monitor | ✅ | ✅ | ✅ |
| Message history per topic (always deleted after 30 minutes) | — | 30 minutes | 30 minutes |
| Topic insights: 14-day usual range per numeric field and one-tap alert suggestions | Up to 10 fields | ✅ | ✅ |
| Alert rules (evaluated on the broker, 24/7) | 5 | 50 | Unlimited |
| Real-time anomaly detection | — | ✅ | ✅ |
| Alert e-mail recipients | 1 | 10 | Unlimited |
| Alert webhooks | 1 | 5 | Unlimited |
| ISA-95 workspace | ✅ | ✅ | ✅ |
| Digital Twin | ✅ | ✅ | ✅ |
| Single sign-on (SSO) | — | ✅ | ✅ |
| Audit log (console, API, MCP) | — | ✅ | ✅ |
| E-mail support | — | ✅ | ✅ |

The **Free** plan is a one-time allowance for new accounts: its 10,000 session minutes do not renew. When they are used up, move to Basic or Scale to keep your broker running. **Basic** and **Scale** are billed monthly; you can cancel anytime, and there is a 30-day money-back guarantee. You can upgrade or downgrade from the dashboard at any time. Upgrades are charged right away, prorated to the rest of the period; downgrades take effect at the end of the paid period. Prices are in USD, excluding VAT and other applicable taxes.

Need higher limits? [Contact us](mailto:support@connectmq.com) for custom plans.

Current prices and details: **[connectmq.com/pricing](https://connectmq.com/pricing/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=plans)**

## What the limits mean

- **Concurrent connections** — clients connected at the same time, across all of your credentials. Browser tabs of the dashboard count too.
- **Max message size** — the largest MQTT packet a client may publish.
- **Session minutes** — the sum of the connected time of all your clients. Basic and Scale get a new allowance every month; the Free plan's allowance is one-time. One client connected for a full month uses about 43,200 minutes.
- **Traffic** — MQTT bytes your clients send to the broker (in) and receive from it (out).
- **Topic insights** — every 15 minutes ConnectMQ summarizes the numeric fields of your messages and keeps the summaries for 14 days. The dashboard and topic pages show each field's usual range and suggest an alert rule just outside it, for example *normally 2–6 °C → alert above 8 °C*, which you create with one tap. On Free this covers up to 10 fields (topic × field), and its summaries are deleted when nobody signs in to the console for 30 days.

## When you reach a limit

The broker answers with the MQTT reason code **`0x97` Quota exceeded**:

| Situation | What happens |
| --- | --- |
| Too many concurrent connections, or no session minutes left | The new connection is refused (CONNACK `0x97`) |
| Session minutes run out while connected | The client is disconnected (DISCONNECT `0x97`) |
| A message is larger than the plan allows | The message is dropped; QoS 1 publishers get PUBACK `0x97` |

The dashboard shows your plan limits and remaining session minutes. See also [[Troubleshooting]].
