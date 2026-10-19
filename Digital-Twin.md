# Digital Twin

The ConnectMQ Digital Twin places CNC machines, robots, furnaces and conveyors in a **3D model of your site** and binds each one to its MQTT topic, so telemetry and status appear right on the equipment.

<p align="center"><a href="https://connectmq.com/digital-twin/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=digital-twin"><img src="https://raw.githubusercontent.com/connectmq/connectmq/main/assets/digital-twin.png" alt="ConnectMQ 3D Digital Twin" width="820"></a></p>

## What you can do

- Place **CNC machines, robots, furnaces and conveyors** in a 3D scene
- **Bind each machine to its MQTT topic** — live telemetry per machine, straight from MQTT
- See **status** (normal / alarm) and the latest values on the equipment and in the side panel
- Organise equipment by **ISA-95** area (see [[Topic Design and ISA-95]])
- **Publish normal or alarm test messages** to any machine to try out the scene and your rules

## How it gets its data

The twin subscribes to the same topics your devices publish. Nothing extra runs on the devices: if a machine publishes JSON telemetry such as

```json
{"temp": 42.5, "rpm": 4500, "load": 58.2}
```

to `acme/izmir/production/line1/cnc-1/telemetry`, binding the CNC model to that topic shows `temp`, `rpm` and `load` on it in real time.

## Tips

- Use one topic per machine and consistent field names across machines of the same type.
- Combine the twin with **rules** to highlight machines in alarm — see [[Dashboard, Rules and Alerts|Dashboard-Rules-and-Alerts]].
- No real machines yet? Publish test messages from the twin or use a [device simulator](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials/mqtt-device-simulator).

More: [Digital Twin](https://connectmq.com/digital-twin/?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=digital-twin)
