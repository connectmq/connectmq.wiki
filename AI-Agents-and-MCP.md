# AI Agents and MCP

ConnectMQ connects AI agents to your devices, in both directions:

- **Devices → agents:** agents read live sensor values, see which devices are online and get alerts as they fire.
- **Agents → devices:** agents publish commands and setpoints to your machines over MQTT, and change topics, ACL rules and alert rules for you.

Agents use the broker you already have. They never create brokers, and they can only do what their API key allows.

📖 Full documentation: **[docs.connectmq.com/agentic-ai](https://docs.connectmq.com/agentic-ai/overview?utm_source=github&utm_medium=wiki&utm_campaign=github-wiki&utm_content=agents)** · [Architecture diagram](https://docs.connectmq.com/agentic-ai/architecture)

## How it fits together

```
AI agent (ChatGPT, Claude, Cursor…)
        │  MCP over HTTPS, API key
        ▼
mcp.connectmq.com  ──►  api.connectmq.com  ──►  your ConnectMQ broker  ◄──►  your devices
   (MCP server)          (Public API)              (MQTT)
```

The MCP server has no database access and no keys of its own. It calls the [[Public API]] with your key, so the same scopes, roles, plan limits and rate limits apply.

## 1. Create an API key

In the [console](https://app.connectmq.com/), open the profile menu at the top right and choose **API keys & AI agents** (just above *Change plan*), then **Create key**.

| Choice | Meaning |
| --- | --- |
| **Read only** | The agent can look: devices, topics, messages, alerts. Good for monitoring. |
| **Read and write** | The agent can also publish commands, create topics and alert rules, and acknowledge alerts. Credentials, ACL, notification channels and webhooks also need the owner or admin role. |
| **Expiry** | Never, 30, 90 or 365 days. |

The key (`cmqk_…`) is shown once. Revoke it on the same page at any time. The page also shows ready-made settings for your agent with your key filled in.

## 2. Connect your agent

MCP server URL: `https://mcp.connectmq.com/mcp` (Streamable HTTP). Send the key in one of three ways:

| Way | Example |
| --- | --- |
| Header | `Authorization: Bearer cmqk_…` |
| Header | `X-API-Key: cmqk_…` |
| In the URL, for clients that only take a URL | `https://mcp.connectmq.com/mcp/cmqk_…` (keep this URL secret) |

**Claude Code**

```bash
claude mcp add --transport http connectmq https://mcp.connectmq.com/mcp \
  --header "Authorization: Bearer cmqk_your_key"
```

**JSON config** (Cursor, Claude Desktop, VS Code and most MCP clients)

```json
{
  "mcpServers": {
    "connectmq": {
      "url": "https://mcp.connectmq.com/mcp",
      "headers": { "Authorization": "Bearer cmqk_your_key" }
    }
  }
}
```

### Setup guide per agent

[ChatGPT](https://docs.connectmq.com/agentic-ai/agents/chatgpt) · [Claude](https://docs.connectmq.com/agentic-ai/agents/claude) · [Gemini](https://docs.connectmq.com/agentic-ai/agents/gemini) · [Claude Code](https://docs.connectmq.com/agentic-ai/agents/claude-code) · [Cursor](https://docs.connectmq.com/agentic-ai/agents/cursor) · [Codex](https://docs.connectmq.com/agentic-ai/agents/codex) · [Grok Bot](https://docs.connectmq.com/agentic-ai/agents/grok-bot) · [Grok Build](https://docs.connectmq.com/agentic-ai/agents/grok-build) · [DeepSeek](https://docs.connectmq.com/agentic-ai/agents/deepseek) · [Perplexity Computer](https://docs.connectmq.com/agentic-ai/agents/perplexity-computer) · [Manus](https://docs.connectmq.com/agentic-ai/agents/manus) · [Claude Cowork](https://docs.connectmq.com/agentic-ai/agents/claude-cowork) · [OpenClaw](https://docs.connectmq.com/agentic-ai/agents/openclaw) · [Kimi K3](https://docs.connectmq.com/agentic-ai/agents/kimi-k3) · [OpenAI dots](https://docs.connectmq.com/agentic-ai/agents/openai-dots) · [Claude Duet](https://docs.connectmq.com/agentic-ai/agents/claude-duet) · [Muse](https://docs.connectmq.com/agentic-ai/agents/muse) · [Hermes Agent](https://docs.connectmq.com/agentic-ai/agents/hermes-agent) · [Cue](https://docs.connectmq.com/agentic-ai/agents/cue) · [Paperclip](https://docs.connectmq.com/agentic-ai/agents/paperclip) · [nanoclaw](https://docs.connectmq.com/agentic-ai/agents/nanoclaw) · [Rakazo](https://docs.connectmq.com/agentic-ai/agents/rakazo) · [Any MCP client](https://docs.connectmq.com/agentic-ai/agents/mcp-server) · [AI Agents CLI](https://docs.connectmq.com/agentic-ai/agents/ai-agents-cli)

## 3. What agents can do (63 tools)

| Area | Tools |
| --- | --- |
| Account | `get_account`, `get_usage`, `list_brokers` |
| Credentials | `create_credential`, `reveal_credential_password`, `delete_credential` |
| Client certificates (mTLS) | `list_client_certificates`, `register_client_certificate`, `revoke_client_certificate`, `set_client_certificate_required` |
| Devices | `list_clients`, `get_clients_summary`, `get_client`, `get_client_history` |
| Topics | `list_topics`, `get_topic`, `create_topic`, `delete_topics`, `update_digital_twin` |
| Messages | `publish_message`, `read_messages` |
| Access control | `get_acl`, `update_acl_settings`, `create_acl_rule`, `update_acl_rule`, `delete_acl_rule`, `reorder_acl_rules`, `check_acl` |
| Alert rules | `list_alert_rules`, `create_alert_rule`, `update_alert_rule`, `delete_alert_rule`, `check_alert_condition`, `get_alert_rule_tuning` |
| Alerts | `list_alerts`, `wait_for_alerts`, `set_alert_status`, `assign_alert`, `get_alert_context`, `resolve_alert` |
| Topic insights | `get_topic_insights`, `create_suggested_alert_rule`, `dismiss_alert_suggestion` |
| Notification channels | `list_notification_channels`, `create_webhook_channel`, `update_notification_channel`, `delete_notification_channel`, `test_notification_channel`, `regenerate_channel_secret` |
| Webhooks | `list_webhooks`, `create_webhook`, `update_webhook`, `delete_webhook`, `test_webhook`, `regenerate_webhook_secret` |
| Approvals | `list_approvals`, `get_approval`, `wait_for_approval` |
| Audit log & team (read-only) | `list_audit_log`, `list_team_members`, `list_team_groups`, `list_invitations` |

Tools that change something are marked as such, so agents ask before using them.

### What is normal for each device

ConnectMQ summarizes every numeric payload field every 15 minutes and keeps 14 days of these summaries, plus one row per field and day for 12 months. `get_topic_insights` gives an agent, per topic and field:

- the usual range of the last 14 days (for example *temperature 2–6 °C*) and the latest 15 minutes,
- the long-term normal once the device has been sending for longer,
- the alert rule ConnectMQ suggests just outside the usual range, and which rules already watch the field.

So an agent can tell whether a value is unusual, explain an alert, or propose rules. `create_suggested_alert_rule` creates a suggestion as the console's one tap does; `dismiss_alert_suggestion` hides it for the whole workspace ("Not now"). On the Free plan this covers up to 10 fields. See [Topic insights](https://docs.connectmq.com/console/topic-insights) and the [Topic insights API](https://docs.connectmq.com/api/insights).

### Handling an alert, with a person in charge

1. `wait_for_alerts` returns the alert as soon as it is raised.
2. `get_alert_context` gives everything needed to investigate it in one call: the rule, each value against its usual range, how often the rule fired in the last 24 hours and how its alerts were resolved in the last 30 days, the topic's latest messages, and suggested next steps with the tool to call.
3. The agent proposes the next step (check the device, assign the alert to someone, loosen a rule that keeps raising false alarms) and acts only once the user agrees. A key's [approval policy](https://docs.connectmq.com/agentic-ai/approvals) can also require a person to approve each change.
4. `resolve_alert` records the outcome (`resolved`, `false_positive`, `expected` or `needs_action`) with a note. People see it on the alert in the console, marked with 🤖.

### Thresholds learned from false alarms

Those outcomes feed back into the rules. When a threshold rule has raised at least 3 false alarms in the last 30 days (and they are at least half of its alerts marked real or false), ConnectMQ works out a new threshold that would not have raised them while every real alarm still fires, for example `{temperature} > 8` → `{temperature} > 10`. Agents get it with `get_alert_rule_tuning` and as the first suggested step in `get_alert_context`; the console shows it on the rule with a **Review** button. The rule only changes when a person agrees: agents propose it and apply it with `update_alert_rule`, under the key's approval policy. See [Thresholds learned from false alarms](https://docs.connectmq.com/console/alerts#thresholds-learned-from-false-alarms).

## Example prompts

- *"Which devices went offline in the last hour?"*
- *"Show me the latest temperature on every machine in line 1."*
- *"Wait for alerts on `acme/#` and tell me what caused each one."*
- *"Investigate the latest alert, tell me whether the value is really unusual, and record the outcome."*
- *"Which alert rules keep raising false alarms? Suggest better thresholds."*
- *"Which fields on line 1 have no alert rule yet? Create the suggested ones for the temperatures."*
- *"Send `{"action":"stop"}` to `acme/line1/press-08/cmd` and check that the press reports stopped."*
- *"Create an alert rule for `{temperature} > 80` on `factory/+/temperature`."*
- *"Send every alert and every device disconnect to `https://example.com/hooks/connectmq`."*

## Good to know

- **Fast commands.** `publish_message` reuses one connection to your broker (client ID `<credential client ID>_api`), so after the first call a command reaches the broker in about 0.1 s. `read_messages` uses `<credential client ID>_api-r1`.
- **A clean device list.** `list_clients` and `get_clients_summary` show only your devices. The API's own connections and console tabs are hidden unless the agent sets `includeApi` or `includeConsole`.
- **New alert rules take about 30 seconds** to start working on the broker. An agent that creates a rule and then tests it should wait that long first.
- **Alert messages** fill `{field}` placeholders from the JSON payload, e.g. `{deviceId} is at {temperature} °C`.
- **Webhooks** deliver `alert.raised`, `client.connected` and `client.disconnected` events, signed with HMAC-SHA256, to your own HTTPS endpoint. See [[Public API]].

## Safety

- Use a **read-only** key when the agent only needs to watch.
- Commands go to real machines: let the agent confirm before it publishes.
- Use an expiry and revoke keys you no longer need.
- Every key shows when and from which IP it was last used.

## Also for AI agents

- [ConnectMQ plugin for Claude](https://github.com/connectmq/connectmq-claude-plugin): skills that teach Claude to write client code, troubleshoot connections, design topics and size plans.
- Broker migration skills: [HiveMQ](https://github.com/connectmq/hivemq-migration-skills) · [Mosquitto](https://github.com/connectmq/mosquitto-migration-skills) · [EMQX](https://github.com/connectmq/emqx-migration-skills) · [VerneMQ](https://github.com/connectmq/vernemq-migration-skills) · [AWS IoT Core](https://github.com/connectmq/aws-iot-core-migration-skills) · [Azure IoT Hub](https://github.com/connectmq/azure-iot-hub-migration-skills)
