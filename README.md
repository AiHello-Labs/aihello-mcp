<p align="center">
  <a href="https://www.aihello.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
      <img src="./assets/logo.png" alt="AiHello" width="140" height="140">
    </picture>
  </a>
</p>

<h1 align="center">AiHello MCP Server</h1>

<p align="center">
  Official remote <a href="https://modelcontextprotocol.io">Model Context Protocol (MCP)</a> server for <strong><a href="https://www.aihello.com">AiHello</a></strong> — ecommerce &amp; PPC analytics and preview-gated optimization across <strong>Amazon</strong>, <strong>Walmart Connect</strong>, <strong>Shopify</strong>, and <strong>WooCommerce</strong>.
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AiHello&connectorUrl=https%3A%2F%2Fwww.aihello.com%2Fmcp">
    <img src="https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white" alt="Add to Claude">
  </a>
  <a href="https://registry.modelcontextprotocol.io/?q=com.aihello%2Fmcp">
    <img src="https://img.shields.io/badge/MCP_Registry-com.aihello%2Fmcp-072541" alt="Official MCP Registry">
  </a>
  <a href="https://glama.ai/mcp/connectors/com.aihello/mcp">
    <img src="https://glama.ai/mcp/connectors/com.aihello/mcp/badges/score.svg" alt="AiHello MCP connector">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
  </a>
</p>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aihello-labs-aihello-mcp-199b9e70/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aihello-labs-aihello-mcp-199b9e70)

---

## Endpoint & Authentication

AiHello runs a hosted **Streamable HTTP** MCP endpoint protected by **OAuth 2.1 + PKCE (`S256`)** with **Dynamic Client Registration (DCR)** — no local package install, runtime, or static API key required.

| Property | Value |
| --- | --- |
| **MCP Server URL** | `https://www.aihello.com/mcp` |
| **Transport** | Streamable HTTP (`streamable-http`) |
| **Official Registry ID** | `com.aihello/mcp` |
| **Authentication** | OAuth 2.1 Authorization Code + PKCE (`S256`) + Dynamic Client Registration (`token_endpoint_auth_method: "none"`) |
| **Protected Resource Metadata (RFC 9728)** | `https://www.aihello.com/.well-known/oauth-protected-resource` |
| **Authorization Server Metadata (RFC 8414)** | `https://www.aihello.com/.well-known/oauth-authorization-server` |
| **Authorization Endpoint** | `https://www.aihello.com/api/mcp/oauth/authorize` |
| **Token Endpoint** | `https://www.aihello.com/api/mcp/oauth/token` |
| **Registration Endpoint (DCR)** | `https://www.aihello.com/api/mcp/oauth/register` |
| **Revocation Endpoint** | `https://www.aihello.com/api/mcp/oauth/revoke` |
| **Channel Scopes** | `amazon` *(default)*, `walmart`, `shopify`, `woocommerce` |

---

## Quick Connect

### Claude (Web & Desktop)
Click **[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AiHello&connectorUrl=https%3A%2F%2Fwww.aihello.com%2Fmcp)** (or open **Customize → Connectors → Add → Custom → Web**), enter `https://www.aihello.com/mcp` with OAuth, sign in to AiHello, select your marketplace profiles, and click **Connect**.

### Claude Code CLI
```bash
claude mcp add --transport http aihello https://www.aihello.com/mcp
```
Then run `/mcp` inside Claude Code to complete browser OAuth sign-in.

### ChatGPT
Open **ChatGPT → Plugins / Apps**, select **AiHello** (or add custom MCP server `https://www.aihello.com/mcp` with OAuth), and complete AiHello consent.

### Cursor / VS Code / Windsurf (`.mcp.json`)
Add `.mcp.json` to your workspace or global MCP configuration:

```json
{
  "mcpServers": {
    "aihello": {
      "type": "streamable-http",
      "url": "https://www.aihello.com/mcp"
    }
  }
}
```

---

## Capabilities

- **Sales & Profitability**: Daily, weekly, and monthly retail sales, SKU-level net profit, period-over-period comparisons, settlement reconciliation, refund tracking, and FBA fee/reimbursement recovery audits.
- **Advertising & AutoPilot**: Sponsored Products, Sponsored Brands, and Sponsored Display campaign & ad-group performance, ACoS/ROAS/TACoS diagnostics, wasted search-term spend reports, converting search-term harvesting, negative-keyword candidates, dayparting schedules, and AutoPilot automation settings.
- **Inventory & Restock**: Demand forecasts, stockout risk detection, inbound FBA shipment tracking, and restock recommendations.
- **Keyword Research & Listing Optimization**: Search Query Performance, keyword demand & rank suggestions, listing SEO quality scores, compliance & suppression diagnostics, account health monitoring, repricing insights, and review request automation.
- **Cross-Channel Ecommerce (`walmart`, `shopify`, `woocommerce`)**: Walmart Connect advertiser, campaign, and search-term analytics, plus Amazon-to-Walmart, Amazon-to-Shopify, and Amazon-to-WooCommerce product draft transfers.
- **Interactive MCP Apps UI**: Includes sandboxed, credential-free interactive MCP Apps widgets (`ui://aihello/*`) alongside structured JSON/text responses for every analytical workflow.

---

## Safety & Permission Model

1. **Mandatory Two-Step Preview & Confirm Writes**: Every mutating operation (bids, campaign budgets/states, keywords, negative keywords, AutoPilot settings, listing updates, repricing actions, review campaigns, or store transfers) requires calling a non-destructive `preview_*` tool (`readOnlyHint: false`, `destructiveHint: false`) first. Live changes (`apply_*` / `submit_*`, `destructiveHint: true`) execute only when the user explicitly confirms the returned single-use `actionId`, backed by idempotent action-status recovery tools.
2. **Least-Privilege Channel & Profile Scoping**: During OAuth consent, users choose which marketplace channels (`amazon`, `walmart`, `shopify`, `woocommerce`) and explicit profiles to authorize. Tool visibility and execution remain bounded by the grant and the user's AiHello RBAC role (`Viewer` accounts are strictly read-only).

---

## Starter Prompts

- *"Show my connected AiHello accounts and summarize last 30 days of sales, ad spend, and estimated net profit."*
- *"Find my top 10 Sponsored Products search terms with clicks and zero orders over the last 30 days, ranked by spend."*
- *"What converting search terms in my auto campaigns should I harvest into manual exact campaigns?"*
- *"Check my inventory restock recommendations and highlight SKUs at risk of stocking out."*
- *"Audit my Amazon account health and list any active listing compliance or suppression issues."*

---

## Inspect & Test on Glama

You can explore the **AiHello** connector listing on [Glama MCP Connectors](https://glama.ai/mcp/connectors/com.aihello/mcp) to:
- Browse the server's tool schemas, safety annotations, and quality score
- Test connection handshakes and inspect capabilities online using the [Glama MCP Inspector](https://glama.ai/mcp/inspector)

---

## Prerequisites & Support

- **Prerequisites**: An active [AiHello](https://www.aihello.com) account with at least one connected marketplace profile (e.g., Amazon Ads / Seller Central; optional Walmart, Shopify, or WooCommerce connections).
- **Website**: [https://www.aihello.com](https://www.aihello.com)
- **Support**: [https://www.aihello.com/contact](https://www.aihello.com/contact) · `info@aihello.com`
- **Privacy Policy**: [https://www.aihello.com/privacy](https://www.aihello.com/privacy)
- **Terms of Service**: [https://www.aihello.com/terms](https://www.aihello.com/terms)
