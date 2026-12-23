# OMDO MCP & Agent Skill

[![OMDO MCP connector on Glama](https://glama.ai/mcp/connectors/dev.omdo/omdo/badges/score.svg)](https://glama.ai/mcp/connectors/dev.omdo/omdo)
[![Get Free API Key](https://img.shields.io/badge/Sandbox-500%20Free%20req%2Fmo-059669)](https://omdo.dev/dashboard/)

Official Agent Skill (`SKILL.md`) and Hosted Streamable HTTP MCP configuration for **[OMDO](https://omdo.dev)** — Verifiable, Point-in-Time SEC EDGAR financial facts, 20-F ADR ratios, ECB FX, Form 8-K events, Form 13F/N-PORT holdings, and exact `Decimal` claim auditing.

## Connect via Hosted MCP (`https://omdo.dev/mcp`)

1. Sign in at **[omdo.dev/dashboard](https://omdo.dev/dashboard/)** for a free `500 req/mo` API key (no card required).
2. Add the Streamable HTTP server to Claude Desktop, Cursor, Codex, or Antigravity:

```json
{
  "mcpServers": {
    "omdo": {
      "type": "streamable-http",
      "url": "https://omdo.dev/mcp",
      "headers": {
        "X-API-Key": "YOUR_OMDO_API_KEY"
      }
    }
  }
}
```

## Install the Agent Skill

```bash
npx skills add wukong7788/omdo-mcp
```

Or copy [`skills/omdo/SKILL.md`](skills/omdo/SKILL.md) into your agent skills directory.

## Links

- **Homepage & Live Playground:** [https://omdo.dev](https://omdo.dev)
- **MCP & REST API Docs:** [https://omdo.dev/docs/mcp/](https://omdo.dev/docs/mcp/)
- **OpenAPI 3.1 / Agent Index:** [https://omdo.dev/llms.txt](https://omdo.dev/llms.txt)
- **Glama Connector:** [https://glama.ai/mcp/connectors/dev.omdo/omdo](https://glama.ai/mcp/connectors/dev.omdo/omdo)
- **Open-Source Research Workbench:** [wukong7788/inversion](https://github.com/wukong7788/inversion)

*(Public SEC EDGAR & ECB data tooling — strictly not investment advice.)*
