# Getting Started

Get a private MQTT broker and connect your first device in about five minutes.

> 💡 Just want to try MQTT first? Use the **[[Free Public MQTT Broker]]** — no account needed.

## 1. Create a free account

Sign up at **[app.connectmq.com/signup](https://app.connectmq.com/signup?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=getting-started)**. The **Serverless (Free)** plan needs no credit card and includes 25 concurrent connections, 256 KB messages and 100,000 session minutes per month (see [[Plans and Limits]]).

## 2. Create a broker

In the dashboard, create a broker. ConnectMQ provisions it for you — there is nothing to install or configure. Each broker is a private instance: no other customer can see or publish to your topics.

## 3. Get your connection details

Open your broker in the dashboard and copy:

| Setting | Where to use it |
| --- | --- |
| **Host** | The broker address your clients connect to |
| **Username** and **password** | MQTT credentials of a device or service |
| **Client ID** | The client identifier issued with the credentials |

Give every device or service **its own credentials**, so you can revoke one without touching the rest (see [[Security]]).

## 4. Connect your first client

Use **TLS on port 8883** for devices and services, and **secure WebSocket on port 8084** (path `/mqtt`) for browsers. Every standard MQTT client works — see [[Connecting Clients]].

**Command line (mosquitto):**

```bash
# Subscribe
mosquitto_sub -h YOUR_BROKER_HOST -p 8883 --tls-use-os-certs \
  -u YOUR_USERNAME -P YOUR_PASSWORD -i YOUR_CLIENT_ID_sub -t "devices/#" -v

# Publish (in a second terminal)
mosquitto_pub -h YOUR_BROKER_HOST -p 8883 --tls-use-os-certs \
  -u YOUR_USERNAME -P YOUR_PASSWORD -i YOUR_CLIENT_ID_pub \
  -t "devices/sensor-1/telemetry" -m '{"temperature":21.5}'
```

**Python (paho-mqtt 2.x):**

```python
import json
import paho.mqtt.client as mqtt

client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="YOUR_CLIENT_ID")
client.username_pw_set("YOUR_USERNAME", "YOUR_PASSWORD")
client.tls_set()  # system CA store, hostname verification on
client.connect("YOUR_BROKER_HOST", 8883)
client.loop_start()
client.publish("devices/sensor-1/telemetry", json.dumps({"temperature": 21.5}), qos=1).wait_for_publish()
client.loop_stop()
client.disconnect()
```

More languages (Node.js, ESP32, Go, Java, C#, Rust, Flutter, Swift/Kotlin, Home Assistant, Node-RED): **[[Code Samples and Tutorials]]**.

## 5. Watch your data arrive

Back in the dashboard, your topic appears in the **topic tree** with a live card showing the latest values. From there you can add **rules and alerts** ([[Dashboard, Rules and Alerts|Dashboard-Rules-and-Alerts]]) or place the device in the **[[Digital Twin]]**.

## Next steps

- 🔐 Lock it down: [[Security]] — per-device credentials and per-topic access control
- 🏭 Plan your topics: [[Topic Design and ISA-95]]
- 🛠️ Something not working? [[Troubleshooting]]
