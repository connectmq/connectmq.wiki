# Dashboard, Rules and Alerts

Every ConnectMQ workspace includes a live dashboard, an ISA-95 topic tree, a topic monitor and threshold-based alerts — so you can watch, inspect and test your MQTT data without extra tools.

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

A rule watches one topic and fires when its condition on payload fields is true:

| Part | Example |
| --- | --- |
| Topic | `acme/izmir/paint/line1/robot-3/telemetry` |
| Condition | `{temp} > 70` |
| Message template | `Alert: robot-3 temperature reached {temp}°C` |

- Conditions use **fields of the JSON payload** in `{braces}`, e.g. `{temp} > 70 AND {rpm} < 1000`.
- The message template fills in live values from the payload.
- Rules can be enabled, edited and deleted per topic.

## Alerts

<p align="center"><a href="https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=alerts"><img src="https://raw.githubusercontent.com/connectmq/connectmq/main/assets/alerts.png" alt="ConnectMQ triggered alerts" width="640"></a></p>

- Every triggered rule lands in an **audit log** with the topic, device, time and the **exact payload** that caused it.
- **Unread, read and archived** views.
- **Browser notifications** as alerts happen.

More: [Dashboard & monitoring](https://connectmq.com/monitoring/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=dashboard) · [Rules & alerts](https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=rules)
