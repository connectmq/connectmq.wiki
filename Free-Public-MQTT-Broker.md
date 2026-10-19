# Free Public MQTT Broker

`broker.connectmq.com` is a **free, shared MQTT broker** for learning, prototyping and testing. Connect any MQTT 3.1.1 or MQTT 5 client and start publishing in seconds — no account, no username, no password.

<p align="center"><a href="https://connectmq.com/public-mqtt-broker/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=public-broker"><img src="https://raw.githubusercontent.com/connectmq/connectmq/main/assets/public-broker.png" alt="Free public MQTT broker broker.connectmq.com" width="720"></a></p>

## Connection details

| Protocol | Port | URL | Notes |
| --- | --- | --- | --- |
| MQTT | 1883 | `mqtt://broker.connectmq.com:1883` | Unencrypted TCP |
| MQTT over TLS | 8883 | `mqtts://broker.connectmq.com:8883` | TLS-encrypted TCP |
| WebSocket | 8083 | `ws://broker.connectmq.com:8083/mqtt` | Path `/mqtt` |
| Secure WebSocket | 8084 | `wss://broker.connectmq.com:8084/mqtt` | Path `/mqtt`, for browsers on HTTPS pages |

Supports **MQTT 3.1.1** and **MQTT 5**. Prefer the encrypted ports whenever your client supports them.

## Try it in 30 seconds

```bash
# Terminal 1: subscribe to everything under your prefix
mosquitto_sub -h broker.connectmq.com -p 1883 -t "your-project/sensors/#" -v

# Terminal 2: publish a reading
mosquitto_pub -h broker.connectmq.com -p 1883 -t "your-project/sensors/temperature" -m '{"temperature":21.5}'
```

## Rules of the road

> ⚠️ **The public broker is shared: anyone can subscribe to any topic, including yours.**

- **Never send** passwords, personal data or anything confidential.
- Use a **unique topic prefix** (`your-project/...`) so your messages don't mix with others'.
- Use a **unique client ID** — a client connecting with the same ID takes over the existing session.
- There is **no guarantee** of availability or message retention, and abusive traffic may be blocked.
- There is **no authentication or access control**, so it is not for production.

## Moving to production

When your devices leave the desk, switch to a private broker. Your code stays the same — only the host, the port (8883 with TLS) and the credentials change.

| | Free public broker | Private broker on ConnectMQ |
| --- | --- | --- |
| Account | Not needed | Free sign-up, no credit card |
| Who can read your topics | **Anyone** | Only your devices |
| Encryption | Optional (TLS on 8883) | TLS on every connection |
| Authentication | None | Username and password per device |
| Per-topic access control | No | Yes |
| Dashboard, rules & alerts | No | Yes |

👉 [Create your free private broker](https://app.connectmq.com/signup?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=public-broker) · next: [[Getting Started]]
