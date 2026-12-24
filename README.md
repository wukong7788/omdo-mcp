# OMDO MCP — SEC EDGAR Financial Data MCP Server & Agent Skill

[![OMDO MCP connector on Glama](https://glama.ai/mcp/connectors/dev.omdo/omdo/badges/score.svg)](https://glama.ai/mcp/connectors/dev.omdo/omdo)
[![Get Free API Key](https://img.shields.io/badge/Sandbox-500%20Free%20req%2Fmo-059669)](https://omdo.dev/dashboard/)

Official Hosted **Streamable HTTP MCP server** and **Agent Skill (`SKILL.md`)** for **[OMDO](https://omdo.dev/)** (`omdo.dev`) — Point-in-Time (`accepted_at <= as_of`) SEC EDGAR financial statements, 20-F ADR ratios, ECB FX, Form 8-K events, Form 13F institutional & N-PORT ETF holdings, and exact `Decimal` claim auditing (`audit_financial_claim`) with no fake zeros (`null` / `MISSING`).

## Connect via Hosted OMDO MCP (`https://omdo.dev/mcp`)

OMDO MCP supports both **OAuth 2.1 browser login (PKCE + Dynamic Client Registration)** and static API keys (`X-API-Key` or `Authorization: Bearer`):

1. Sign in at **[omdo.dev/dashboard](https://omdo.dev/dashboard/)** for a free `500 req/mo` API key (no card required), or point an OAuth-capable MCP client directly at `https://omdo.dev/mcp`.
2. Add the Streamable HTTP server to Claude Desktop, Cursor, Claude Code, Codex, or Antigravity:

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

Full tool reference and setup guide: **[OMDO MCP Server Documentation](https://omdo.dev/docs/mcp/)**.

## Install the Agent Skill

```bash
npx skills add wukong7788/omdo-mcp
```

Or copy [`skills/omdo/SKILL.md`](skills/omdo/SKILL.md) into your agent skills directory.

## 11 Built-in MCP Tools

- `get_company_snapshot` — Latest FY, trailing 4Q, strict 4Q TTM, 27 ratios, optional `share_price` valuation, ADR & QC flags
- `get_financials_pit` — Historical annual & quarterly SEC statements strictly bounded by `accepted_at <= as_of`
- `compare_peers` — USD-normalized peer scorecard across up to 10 tickers
- `get_fund_holdings_nport` / `get_security_holders_nport` — SEC N-PORT ETF & mutual fund look-throughs
- `get_company_events_8k` — PIT-bounded Form 8-K events (`Item 4.02` non-reliance & `Item 2.02` earnings releases)
- `get_institutional_holdings_13f` / `get_security_institutional_holders_13f` — Form 13F-HR holdings with `13F-HR/A` precedence & exact `Decimal` QoQ diffs
- `get_restatements_and_qc` — `10-K/A` & `10-Q/A` restatement diffs + accounting identity QC flags
- `get_recent_filings` — Market-wide SEC EDGAR filing feed ordered by `accepted_at` UTC
- `audit_financial_claim` — Exact `Decimal` claim verifier (`MATCH`, `SCALE_MISMATCH`, `SIGN_MISMATCH`, `MISMATCH`)

## Links

- **OMDO MCP Server Docs:** [https://omdo.dev/docs/mcp/](https://omdo.dev/docs/mcp/)
- **OMDO Homepage & Playground:** [https://omdo.dev/](https://omdo.dev/)
- **Pricing & Commercial License:** [https://omdo.dev/pricing/](https://omdo.dev/pricing/)
- **Agent Spec (/llms.txt):** [https://omdo.dev/llms.txt](https://omdo.dev/llms.txt)
- **Glama Connector:** [https://glama.ai/mcp/connectors/dev.omdo/omdo](https://glama.ai/mcp/connectors/dev.omdo/omdo)
- **Open-Source Research Workbench:** [wukong7788/inversion](https://github.com/wukong7788/inversion)

*(Public SEC EDGAR & ECB data tooling — strictly not investment advice.)*
