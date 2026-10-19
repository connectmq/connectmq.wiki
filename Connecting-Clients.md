# Connecting Clients

ConnectMQ implements the MQTT specification, not a proprietary dialect: any standard MQTT client library, tool or gateway works. No SDK is required.

## Endpoints and ports

| Transport | Port | URL | Use it for |
| --- | --- | --- | --- |
| MQTT over TLS | **8883** | `mqtts://YOUR_BROKER_HOST:8883` | ✅ Devices and services |
| Secure WebSocket | **8084** | `wss://YOUR_BROKER_HOST:8084/mqtt` | ✅ Browser apps on HTTPS pages |
| MQTT (TCP) | 1883 | `mqtt://YOUR_BROKER_HOST:1883` | Unencrypted, quick tests only |
| WebSocket | 8083 | `ws://YOUR_BROKER_HOST:8083/mqtt` | Unencrypted, quick tests only |

Your broker host and credentials are shown in the dashboard. The WebSocket path is always `/mqtt`.

## Protocol versions

- **MQTT 3.1.1** and **MQTT 5** are supported on every endpoint.
- MQTT 5 clients receive **reason codes** that explain refused connections, subscriptions and publishes (see [[Troubleshooting]]) and can use **user properties**.

## Supported MQTT features

- Publish / subscribe with `+` (single level) and `#` (multi level) wildcards
- QoS 0 and QoS 1 (QoS 2 and shared subscriptions on Serverless (Paid) and above — see [[Plans and Limits]])
- Retained messages for last-known state
- Last Will and Testament for presence detection
- Persistent sessions for clients that reconnect
- MQTT 5 reason codes and user properties

## Client IDs

- **Every connection needs a unique client ID.** If a second client connects with the same ID, it takes over the session and the first one is disconnected.
- Use the client ID issued with your credentials. To run several clients with the same credentials (for example a device and a test script), add a suffix: `YOUR_CLIENT_ID_<something>`.
- Never put secrets in client IDs or topic names — they appear in logs and dashboards.

## TLS

- The broker presents a certificate from a public CA, so the **system CA store** of your OS or runtime verifies it — no custom CA file needed in most clients.
- Keep **hostname verification on**. Never "fix" certificate errors by disabling verification.
- On microcontrollers (ESP32 and similar) load the root CA certificate (e.g. with `setCACert(...)`) instead of `setInsecure()`.

## Minimal examples

**Node.js (MQTT.js 5):**

```javascript
import mqtt from "mqtt";

const client = mqtt.connect("mqtts://YOUR_BROKER_HOST:8883", {
  clientId: "YOUR_CLIENT_ID",
  username: "YOUR_USERNAME",
  password: "YOUR_PASSWORD",
});

client.on("connect", () => {
  client.subscribe("devices/+/telemetry", { qos: 1 });
  client.publish("devices/service-1/telemetry", JSON.stringify({ temperature: 21.5 }), { qos: 1 });
});
client.on("message", (topic, payload) => console.log(topic, payload.toString()));
```

**Browser (MQTT.js over secure WebSocket):**

```javascript
const client = mqtt.connect("wss://YOUR_BROKER_HOST:8084/mqtt", {
  clientId: "YOUR_CLIENT_ID_web",
  username: "YOUR_USERNAME",
  password: "YOUR_PASSWORD",
});
```

**mosquitto CLI:**

```bash
mosquitto_sub -h YOUR_BROKER_HOST -p 8883 --tls-use-os-certs \
  -u YOUR_USERNAME -P YOUR_PASSWORD -t "devices/#" -v
```

Complete, ready-to-run examples for 12 languages and platforms: **[[Code Samples and Tutorials]]**.

## Best practices

- Use **QoS 1** for telemetry you must not lose; QoS 0 for high-rate data where the next sample replaces the last.
- Use **retained messages** for state (online/offline, last configuration), not for every telemetry sample.
- Set a **Last Will** on a status topic so dashboards see unexpected disconnects.
- Reconnect with **exponential backoff** and resubscribe after reconnecting (or use persistent sessions).
- Keep payloads small and structured — JSON with a timestamp is a good default.
