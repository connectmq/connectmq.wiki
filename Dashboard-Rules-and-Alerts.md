# Dashboard, Rules and Alerts

Every ConnectMQ workspace includes a live dashboard, an ISA-95 topic tree, a topic monitor and broker-side alerts with e-mail and webhook notifications — so you can watch, inspect and test your MQTT data without extra tools.

## Live dashboard

<p align="center"><a href="https://connectmq.com/monitoring/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=dashboard"><img src="https://raw.githubusercontent.com/connectmq/connectmq/main/assets/dashboard.png" alt="ConnectMQ dashboard: broker status, ISA-95 topic tree and live value cards" width="820"></a></p>

- **Broker status** and endpoint at a glance
- **Active topics, monitored devices and active alerts**
- A **live card for every topic** with its latest values and sparkline trends
- An **ISA-95 topic tree** to search and expand the whole namespace (see [[Topic Design and ISA-95]])

## Topic monitor

Open any topic to see:

- the latest payload and every field extracted from JSON
- the message log of incoming and outgoing messages
- a **publish panel** to send test messages to the topic with the QoS of your choice

## Rules

<p align="center"><a href="https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=rules"><img src="https://raw.githubusercontent.com/connectmq/connectmq/main/assets/rules.png" alt="ConnectMQ alert rules" width="820"></a></p>

Rules are **evaluated on your broker, 24/7** — alerts fire even when no browser is open. A rule watches a topic (wildcards such as `sensors/+/temp` or `acme/#` are allowed) and fires when its condition is met:

| Part | Example |
| --- | --- |
| Topic | `acme/izmir/paint/line1/+/telemetry` |
| Condition | `{temp} > 70` |
| Message template | `Alert: {temp}°C on {deviceId}` |
| Cooldown | 5 minutes |

- **Threshold rules** use **fields of the JSON payload** in `{braces}`, e.g. `{temp} > 70 AND {rpm} < 1000`, with arithmetic such as `{power} / {voltage} > 10`.
- **Anomaly rules** (Basic and Scale) learn the normal range of a field and fire when a value deviates from it — no fixed threshold needed.
- The message template fills in live values from the payload.
- A **cooldown** stops the same rule from firing again too soon.
- Rules can be enabled, edited and deleted per topic. New and changed rules take effect within about 30 seconds.

## Notification channels

Send alerts outside the dashboard:

- **E-mail** — to any address, after the recipient confirms a verification e-mail. Every alert e-mail has an unsubscribe link.
- **Webhooks** — an HTTPS `POST` with a JSON body, signed with HMAC-SHA256 in the `X-ConnectMQ-Signature` header so you can verify it came from ConnectMQ. Failed deliveries are retried.

One rule can notify several e-mail recipients and webhooks at the same time. The number of rules, recipients and webhooks depends on your plan — see [[Plans and Limits]].

## Alerts

<p align="center"><a href="https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=alerts"><img src="https://raw.githubusercontent.com/connectmq/connectmq/main/assets/alerts.png" alt="ConnectMQ triggered alerts" width="640"></a></p>

- Every triggered rule lands in an **audit log** with the topic, device, time and the **exact payload** that caused it.
- **Unread, read and archived** views.
- **Browser notifications** while the dashboard is open.
- **Forward** any alert to an e-mail recipient or webhook by hand.

More: [Dashboard & monitoring](https://connectmq.com/monitoring/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=dashboard) · [Rules & alerts](https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=rules)
