# Code Samples and Tutorials

All code lives in **[connectmq/mqtt-code-samples](https://github.com/connectmq/mqtt-code-samples)** (MIT license). Every example runs on the [[Free Public MQTT Broker]] right away and on your private ConnectMQ broker by changing only the host, port and credentials.

## Basic examples — 12 languages and platforms

Connect, subscribe and publish a JSON reading. Each folder has a `public-broker/` and a `private-broker/` version.

| Language / platform | Library | Code |
| --- | --- | --- |
| Python | paho-mqtt 2.x | [python/](https://github.com/connectmq/mqtt-code-samples/tree/main/python) |
| Node.js | MQTT.js 5 | [nodejs/](https://github.com/connectmq/mqtt-code-samples/tree/main/nodejs) |
| ESP32 | PubSubClient (Arduino) | [esp32/](https://github.com/connectmq/mqtt-code-samples/tree/main/esp32) |
| Go | Eclipse Paho Go | [go/](https://github.com/connectmq/mqtt-code-samples/tree/main/go) |
| CLI | mosquitto_pub / mosquitto_sub | [cli/](https://github.com/connectmq/mqtt-code-samples/tree/main/cli) |
| Java | Eclipse Paho Java Client | [java/](https://github.com/connectmq/mqtt-code-samples/tree/main/java) |
| C# (.NET) | MQTTnet 4 | [csharp/](https://github.com/connectmq/mqtt-code-samples/tree/main/csharp) |
| Rust | rumqttc | [rust/](https://github.com/connectmq/mqtt-code-samples/tree/main/rust) |
| Dart (Flutter) | mqtt_client | [dart-flutter/](https://github.com/connectmq/mqtt-code-samples/tree/main/dart-flutter) |
| Swift / Kotlin | CocoaMQTT · HiveMQ MQTT Client | [swift-kotlin/](https://github.com/connectmq/mqtt-code-samples/tree/main/swift-kotlin) |
| Home Assistant | MQTT integration | [home-assistant/](https://github.com/connectmq/mqtt-code-samples/tree/main/home-assistant) |
| Node-RED | mqtt in / mqtt out nodes | [node-red/](https://github.com/connectmq/mqtt-code-samples/tree/main/node-red) |

## Tutorials — 58 complete projects

The code of every tutorial in the [ConnectMQ blog](https://connectmq.com/blog/category/iot-tutorials/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=code-samples), grouped by stack: **[mqtt-code-samples/tutorials](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials)**

Highlights:

| Topic | Tutorials |
| --- | --- |
| 🗄️ Store MQTT data | [SQLite](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-to-sqlite-python) · [InfluxDB](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/store-mqtt-data-in-influxdb) · [TimescaleDB](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-to-timescaledb) · [MongoDB](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-to-mongodb) · [CSV](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/log-mqtt-messages-to-csv) |
| 📈 Dashboards | [TIG stack](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/tig-stack-docker-compose) · [Grafana](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/grafana-mqtt-datasource) · [Streamlit](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/streamlit-mqtt-dashboard) · [React](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/react-mqtt) · [Vue](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/vue-mqtt) · [Angular](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/angular-mqtt) |
| 📱 Apps | [Android](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/android-mqtt-kotlin) · [iOS](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/ios-mqtt-swift) · [Flutter](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/flutter-mqtt) · [.NET MAUI](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/net-maui-mqtt) · [Unity](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/unity-mqtt-client) |
| 🔔 Alerts & bots | [Email alerts](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-email-alerts-python) · [Telegram bot](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-telegram-bot) · [Grafana alerts](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/grafana-alerts-iot-sensor-data) |
| 🧪 Testing | [Device simulator](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-device-simulator) · [Testing MQTT clients](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/testing-mqtt-clients) · [Load testing](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-load-testing-tools) · [mosquitto commands](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mosquitto-pub-mosquitto-sub-examples) |
| 🔐 Robust clients | [Python TLS](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/python-mqtt-tls) · [Reconnect & backoff](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/paho-mqtt-reconnect) · [Async Python](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/aiomqtt-asyncio) |

## Contributing

Found a bug or want another language? Open an issue or pull request in [mqtt-code-samples](https://github.com/connectmq/mqtt-code-samples).
