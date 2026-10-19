# Troubleshooting

Most connection problems show up as an MQTT **reason code**. MQTT 5 clients report the code (and often a reason string); MQTT 3.1.1 clients report the closest return code.

## Connection refused

| Reason code | Meaning | What to check |
| --- | --- | --- |
| `0x86` Bad user name or password | Wrong or missing credentials | Copy username and password again from the dashboard; credentials are case-sensitive |
| `0x85` Client identifier not valid | Empty client ID, a client ID your credentials may not use, or one already in use by another account | Use the client ID issued with the credentials, or `YOUR_CLIENT_ID_<suffix>` |
| `0x87` Not authorized | The credentials may not connect to this broker or port | Check the host and port in the dashboard; deleted brokers revoke their credentials |
| `0x97` Quota exceeded | Plan limit reached: concurrent connections, session minutes or connection rate | See [[Plans and Limits]]; close unused clients or upgrade |
| `0x89` Server busy | Too many connection attempts in a short time | Add a backoff (e.g. 1 s → 2 s → 4 s … max 60 s) before reconnecting |
| `0x8A` Banned | The IP address made too many failed attempts and is temporarily blocked | Fix the credentials, then wait before retrying |
| `0x88` Server unavailable | The broker could not verify the connection | Retry with backoff |

## Disconnected after connecting

| Symptom | Likely cause |
| --- | --- |
| DISCONNECT `0x8E` Session taken over | Another client connected **with the same client ID**. Give every client a unique ID |
| DISCONNECT `0x97` Quota exceeded | Monthly session minutes ran out, or too many unacknowledged QoS 1/2 messages |
| DISCONNECT `0x8D` Keep alive timeout | The client sent nothing for longer than its keep-alive interval (the broker caps keep-alive at 600 s). Keep the client's network loop running so it sends PINGREQs |

## Publish or subscribe rejected

| Reason code | Meaning |
| --- | --- |
| PUBACK / SUBACK `0x87` Not authorized | Access control does not allow this client to publish or subscribe to the topic — see [[Security]] |
| PUBACK `0x97` Quota exceeded | Message too large or too many messages per second for the plan |
| SUBACK `0x97` Quota exceeded | Too many subscriptions for the plan |
| SUBACK `0x8F` Topic filter invalid | Malformed filter: `+` and `#` must fill a whole level, `#` only at the end |

With **QoS 0** there is no acknowledgement, so a rejected publish is silently dropped — use QoS 1 while debugging.

## TLS errors

| Error | Fix |
| --- | --- |
| `CERTIFICATE_VERIFY_FAILED` / unknown CA | Update the OS CA store. On macOS with Python from python.org run *Install Certificates.command*, or use `certifi` |
| Hostname mismatch | Connect with the exact host name from the dashboard, not an IP address |
| ESP32 handshake fails | Load the root CA with `setCACert(...)`; check the device clock (certificates need the correct time) |
| Timeout on 8883 | The network blocks the port — try secure WebSocket on **8084** |

Never solve TLS errors by disabling certificate verification.

## No messages arrive

- The subscriber and publisher use **exactly the same topic** (topics are case-sensitive, `/` matters).
- The subscriber is connected **before** the publish, or the message is **retained**.
- Wildcards: `#` does not match topics starting with `$`; `+` matches exactly one level.
- On the [[Free Public MQTT Broker]], make sure you use a unique prefix — and that someone else isn't using the same client ID.
- Use the dashboard's **topic monitor** to see whether the broker receives the message at all.

Still stuck? Contact us through [connectmq.com](https://connectmq.com/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=troubleshooting).
