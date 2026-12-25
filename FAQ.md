# FAQ

### What is ConnectMQ?
A private, managed MQTT broker with a live dashboard, rules, alerts and a 3D digital twin built in. You connect devices with any standard MQTT client; ConnectMQ runs the broker.

### What does "managed" mean?
You don't install, configure, patch or monitor a server. ConnectMQ handles installation, upgrades and daily operations.

### Can I start for free?
Yes. The **Free** plan needs no credit card: 5 concurrent connections, 256 KB messages, 10,000 session minutes and 100 MB of traffic in total, plus 14-day topic insights and alert suggestions for up to 10 fields. When you need more, Basic ($39/month) and Scale ($199/month) renew their minutes every month. See [[Plans and Limits]].

### Is my broker shared with other customers?
No. Each customer gets a private broker instance — no other tenant can subscribe to or publish into your topics. Only the [[Free Public MQTT Broker]] is shared.

### Do I need a special SDK?
No. ConnectMQ implements the MQTT specification. Any MQTT 3.1.1 or MQTT 5 client library, tool or gateway works.

### Which port should I use?
**8883** (MQTT over TLS) for devices and services, **8084** (secure WebSocket, path `/mqtt`) for browser apps. Ports 1883 and 8083 are unencrypted and meant for quick tests only. See [[Connecting Clients]].

### Can browsers connect directly?
Yes, over secure WebSocket (`wss://…:8084/mqtt`) with clients such as MQTT.js — no proxy needed.

### Is my traffic encrypted?
Yes, when you connect over mqtts (8883) or wss (8084). TLS and authentication are included in every plan; per-topic access control is included in Basic and Scale. See [[Security]].

### Can I restrict what each device may do?
Yes. Per-topic access control decides which client may publish or subscribe to which topic, so each device can be limited to its own branch of the topic tree.

### Do I have to change my code when I switch plans?
No. Every plan uses standard MQTT; typically only the connection details change.

### Where can I find example code?
In [connectmq/mqtt-code-samples](https://github.com/connectmq/mqtt-code-samples): basic examples in 12 languages and 58 complete tutorials. See [[Code Samples and Tutorials]].

### My client can't connect — what now?
Check the reason code in [[Troubleshooting]]. The most common causes are a wrong password, a duplicate client ID and a blocked port.
