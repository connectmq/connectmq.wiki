# Plans and Limits

Every plan uses standard MQTT 3.1.1 and MQTT 5, so you never change your code when you switch plans — typically only the connection details change.

## Compare plans

| | **Free** | **Basic** | **Scale** |
| --- | --- | --- | --- |
| Price | $0, no credit card | $39 / month | $199 / month |
| Session minutes | 10,000 in total (one-time) | 1,000,000 / month | 10,000,000 / month |
| Concurrent connections | 5 | 100 | 1,000 |
| Max message size | 256 KB | 256 KB | 256 KB |
| New connections per second | 5 | 10 | 50 |
| Messages per second per client | 20 | 50 | 100 |
| Subscriptions per client | 20 | 50 | 100 |
| Retained messages | 100 | 1,000 | 10,000 |
| Max session expiry | 1 hour | 2 hours | 24 hours |
| MQTT 3.1.1 / 5, WebSocket, TLS | ✅ | ✅ | ✅ |
| QoS 0, 1 and 2 | ✅ | ✅ | ✅ |
| Username / password auth | ✅ | ✅ | ✅ |
| Wildcard subscriptions | ✅ | ✅ | ✅ |
| Shared subscriptions | — | ✅ | ✅ |
| Per-topic access control | — | ✅ | ✅ |
| Dashboard and topic monitor | ✅ | ✅ | ✅ |
| Alert rules (evaluated on the broker, 24/7) | 5 | 50 | Unlimited |
| Real-time anomaly detection | — | ✅ | ✅ |
| Alert e-mail recipients | 1 | 10 | Unlimited |
| Alert webhooks | 1 | 5 | Unlimited |
| ISA-95 workspace | ✅ | ✅ | ✅ |
| Digital Twin | ✅ | ✅ | ✅ |

The **Free** plan is a one-time allowance for new accounts: its 10,000 session minutes do not renew. When they are used up, move to Basic or Scale to keep your broker running. **Basic** and **Scale** are billed monthly; you can cancel anytime, and there is a 30-day money-back guarantee. You can upgrade or downgrade from the dashboard at any time. Upgrades are charged right away, prorated to the rest of the period; downgrades take effect at the end of the paid period. Prices are in USD, excluding VAT and other applicable taxes.

Need higher limits? [Contact us](mailto:support@connectmq.com) for custom plans.

Current prices and details: **[connectmq.com/pricing](https://connectmq.com/pricing/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=plans)**

## What the limits mean

- **Concurrent connections** — clients connected at the same time, across all of your credentials. Browser tabs of the dashboard count too.
- **Max message size** — the largest MQTT packet a client may publish.
- **Session minutes** — the sum of the connected time of all your clients. Basic and Scale get a new allowance every month; the Free plan's allowance is one-time. One client connected for a full month uses about 43,200 minutes.

## When you reach a limit

The broker answers with the MQTT reason code **`0x97` Quota exceeded**:

| Situation | What happens |
| --- | --- |
| Too many concurrent connections, or no session minutes left | The new connection is refused (CONNACK `0x97`) |
| Session minutes run out while connected | The client is disconnected (DISCONNECT `0x97`) |
| A message is larger than the plan allows | The message is dropped; QoS 1 publishers get PUBACK `0x97` |

The dashboard shows your plan limits and remaining session minutes. See also [[Troubleshooting]].
