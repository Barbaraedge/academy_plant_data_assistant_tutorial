# Plant data assistant with a local LLM

Sample configurations for the Barbara Academy tutorial *Plant data assistant
with a local LLM*: an assistant on the Edge Node answers questions about
production data in natural language. **Ollama - CPU** serves the language model
`qwen2.5:3b`, **Data MCP Gateway** gives it read-only access to InfluxDB through
the Model Context Protocol (MCP), and **Open WebUI** is the chat. The data never
leaves the node.

Follow the tutorial at <https://academy.barbara.tech/guides/smart-manufacturing/plant-data-assistant/overview/>.

The assistant reads the data of the
[OEE and energy monitoring](https://github.com/Barbaraedge/academy_oee_energy_monitoring_tutorial)
sample, so deploy that use case on the node first.

## Contents

| File | What it holds |
|---|---|
| `app-configs/appconfig-data-mcp-gateway.json` | App Config of Data MCP Gateway: the InfluxDB source of plant A and four named queries (`shift_kpis`, `shift_losses`, `shift_energy`, `oee_history`). |
| `app-configs/appconfig-open-webui.json` | App Config of Open WebUI: the Data MCP Gateway tool server and the context guard. Replace `YOUR_DATA_MCP_TOKEN` with the token you set in `DATA_MCP_AUTH_TOKENS`. |

## Architecture

```
Web browser ──> Open WebUI (:3010) ──prompts──> Ollama - CPU (:11434, qwen2.5:3b)
                     │
                     └──MCP tools──> Data MCP Gateway (:8090/mcp) ──Flux──> InfluxDB (bucket acme)
```

All three applications come from the Barbara Marketplace and reach each other
on the `barbaraServices` network by their aliases `ollama` and `data-mcp`.

## Named queries designed for a small model

A 3-billion-parameter model often gets the arguments of generic tools wrong, so
every question the assistant answers has its own named query:

- No parameters: the model only has to pick the right tool.
- One self-describing text line per value (`oee: 66.9`, `speed: 79.47 min`), so
  the model reads each figure with its name.
- A description that lists what the query returns and its units.

Add a named query with the same pattern to answer a new kind of question, then
stop and start the gateway: it reads its App Config only on startup.

## Disclaimer

The plant data is simulated for a demo and does not come from a real plant.
Acme is a fictitious company. A small language model can copy a figure wrongly:
check the answers against the tool results or the dashboard before acting on
them.

## License

This sample is released under the [Apache License 2.0](LICENSE).
