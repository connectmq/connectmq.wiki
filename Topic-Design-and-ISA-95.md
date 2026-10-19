# Topic Design and ISA-95

Good topic names keep thousands of signals navigable, make permissions simple and let dashboards group data automatically. ConnectMQ's workspace organises topics on the **ISA-95** hierarchy — the way plants are organised.

## The ISA-95 hierarchy

| Level | Meaning | Example |
| --- | --- | --- |
| Enterprise | Company | `acme` |
| Site | Plant or location | `izmir` |
| Area | Department or hall | `paint` |
| Line | Production line or cell | `line1` |
| Equipment | Machine or device | `robot-3` |
| Tag / signal | What is measured | `telemetry`, `status`, `alarms` |

Resulting topic:

```
acme/izmir/paint/line1/robot-3/telemetry
```

The dashboard recognises devices from these paths and shows them in the topic tree, grouped by site, area and line.

## Naming rules

- Use **lowercase** and `-` or `_`; avoid spaces and special characters.
- Put the **most general level first** and the signal last.
- Don't start topics with `$` — those are reserved for the broker.
- Keep **one device per branch**, so access control can be granted per branch (`acme/izmir/paint/line1/robot-3/#`).
- Never put secrets or personal data in topic names.

## Separate data by purpose

| Topic suffix | Use | Retained? |
| --- | --- | --- |
| `.../telemetry` | Periodic measurements (JSON) | No |
| `.../status` | Online / offline, current state | Yes |
| `.../alarms` | Events raised by the device | No |
| `.../commands` | Commands to the device | No |

## Wildcards

- `+` matches exactly one level: `acme/izmir/+/+/+/telemetry` — telemetry of every machine in the site.
- `#` matches all remaining levels: `acme/izmir/paint/#` — everything in the paint hall.

## Payloads

JSON with a timestamp is a good default:

```json
{"ts": "2026-10-19T08:15:00Z", "temperature": 72.4, "rpm": 4688}
```

Numeric fields in JSON payloads can be used directly in **rules** (`{temperature} > 70`) and appear as live values with sparklines on the dashboard — see [[Dashboard, Rules and Alerts|Dashboard-Rules-and-Alerts]].

## Sparkplug B

Sparkplug B topics (`spBv1.0/...`) are standard MQTT topics and pass through the broker like any other.
