# WisePPC MCP Server

A remote MCP server for **Amazon Ads**, **Amazon Seller Central**, **eBay** and **Walmart** (US). Connect Claude, Grok,
ChatGPT or any MCP client to [WisePPC](https://wiseppc.com), and your AI agent can read your ads, profit, inventory,
listings and Brand Analytics, and propose changes that by default wait for a person's approval in WisePPC.

- **Endpoint:** `https://mcp.wiseppc.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE using your WisePPC account, or a scoped WisePPC API key for headless agents
- **Hosted:** by WisePPC on AWS in the United States. Nothing to install or run.

This repository is documentation only. The server is operated by WisePPC; its source is not published.

## What your agent can do

- **Amazon Ads** (Sponsored Products, Sponsored Brands, Sponsored Display): about 24 months of daily history,
  including search terms, plus hourly performance down to campaign, ad group, ad, target and placement, impression
  share, change history and Amazon Attribution. Changes to campaigns, ad groups, ads, keywords and product targets,
  negatives, budgets, bids, portfolios, rules and creative assets.
- **Amazon Seller Central:** sales and traffic, SKU profit after itemized Amazon fees, COGS, payouts, inventory
  across FBA and AWD, returns, listings and catalog health, A+ Content, Brand Store and Brand Analytics. Changes to
  listings, A+ Content and Brand Story, Brand Store pages, AWD orders and Multi-Channel Fulfillment cancels.
- **eBay:** Promoted Listings, listings, traffic, orders, finances, post-order cases and buyer messages. Changes
  to Promoted Listings and listings, and replies to buyer messages.
- **Walmart (US):** items and listing quality, item performance, inventory, orders, returns, cancellations, seller
  performance, search insights and pricing incentives. Changes to items, prices, inventory, lag times, orders and
  returns. Walmart advertising, WFS inbound shipments and shipping labels are not included.
- **Your settings:** AI Preferences, Target ACOS and unit economics, search-term rank tracking, and event
  subscriptions.

Shopify is next.

## Connect

Full setup for each client: [wiseppc.com/mcp/#connect](https://wiseppc.com/mcp/#connect).

| Client | How |
|---|---|
| Claude.ai, Claude Desktop | Find WisePPC in Claude's connector directory and click **Connect**, or add a custom connector with `https://mcp.wiseppc.com/mcp`. |
| Claude Code | Install the plugin: `/plugin marketplace add wiseppc/claude-code-plugin`, then `/plugin install wiseppc@wiseppc`. Or: `claude mcp add --transport http wiseppc https://mcp.wiseppc.com/mcp`. Then open `/mcp`, choose `wiseppc` and **Authenticate**. |
| Grok Bot | Create a scoped API key in WisePPC, then add `https://mcp.wiseppc.com/mcp` in Grok Bot with the header `Authorization: Bearer <your WisePPC API key>`. |
| Grok Build (formerly Cursor) | Add `{ "mcpServers": { "wiseppc": { "url": "https://mcp.wiseppc.com/mcp" } } }` to `~/.cursor/mcp.json` and sign in from the MCP settings. |
| ChatGPT, custom connection | Reads and proposes changes. In ChatGPT on the web, open **Plugins → Add → Add custom MCP server**. Enter a name and `https://mcp.wiseppc.com/mcp`, choose **OAuth**, accept the risk notice, click **Create as a plugin**, then continue to the WisePPC sign-in and approve it. |
| ChatGPT, WisePPC app | Connect the [WisePPC app](https://chatgpt.com/plugins/plugin_asdk_app_6b1edc53a6e481918a8f6f7db05caec5). It reads Amazon data and can draft a change as text, but can't send the change to WisePPC. |
| Codex | `codex mcp add wiseppc --url https://mcp.wiseppc.com/mcp` |
| Google Antigravity | Add `{ "mcpServers": { "wiseppc": { "url": "https://mcp.wiseppc.com/mcp" } } }` to `~/.gemini/config/mcp_config.json` and sign in from its MCP settings. |
| Gemini CLI | `gemini mcp add --scope project --transport http wiseppc https://mcp.wiseppc.com/mcp`. Gemini CLI needs a paid Gemini API key or a Gemini Code Assist Standard or Enterprise license; with a personal Google account, use Antigravity. |
| Other MCP clients | Add `{ "mcpServers": { "wiseppc": { "url": "https://mcp.wiseppc.com/mcp" } } }` to the client's MCP config and sign in from its MCP settings. |
| Headless agents, n8n, scripts | An owner or admin creates a scoped API key in WisePPC under **AI Integration → Connections & Permissions**. Send it as `Authorization: Bearer <your WisePPC API key>`. |

When you sign in, you choose one WisePPC business and approve the connection in your browser. The AI client never
sees your password. A connection is bound to that one business; another business needs its own sign-in.

## Permissions

Permissions live on the connection or API key, and an owner or admin manages them in WisePPC under **AI
Integration → Connections & Permissions**. Changes apply on the next request.

- **Reads:** every read-only dataset is available for the accounts and marketplaces the connection selects.
- **Personal data** (a buyer's or customer's name, email, phone, address or identifying ID) has its own
  switch. It starts on when an owner or admin signs in, and off for other members' sign-ins and for new API keys. An
  owner or admin can turn it on or off per connection or key.
- **Writes are Gated by default:** your agent proposes a change, and a person signed in to WisePPC approves it in
  **AI Integration → AI Actions** before it runs. An owner or admin can set an operation to **Direct** (runs
  without waiting) or **Off**, per account and marketplace. Deleting (archiving) Amazon Ads campaigns, ad groups,
  ads and targets can never be set to Direct: it always waits for a person. An agent can never approve a change.
- **Dry run:** many operations accept `request.preview: true`. WisePPC checks the permission and the request and
  queues nothing.
- **Revoke** a connection or key at any time in WisePPC; it stops working on the very next request.

The full list of changes an AI agent can make, with which ones can be Direct and which take a dry run:
[wiseppc.com/docs/mcp/#changes-an-ai-agent-can-make](https://wiseppc.com/docs/mcp/#changes-an-ai-agent-can-make).

## Tools

| Tool | What it does |
|---|---|
| `get_session_context` | Start here: the connected business, accounts and marketplaces, permissions, saved preferences and connection health. |
| `describe` | Find datasets, SQL tables, analysis runbooks and change operations, with their fields and request schemas. |
| `query` | Structured analytics by field name, no SQL: metrics, breakdowns, filters, period comparison. |
| `run_sql` | Read-only SQL for joins, ranks and custom math, isolated to your business. |
| `get_report` | Ready-made reports: account health check, product performance, unadvertised products, Attribution links. |
| `get_entities` | Current campaigns, ad groups, ads, targets, portfolios, creative assets and Brand Store pages, in Amazon's shape. |
| `get_marketplace_data` | Listings, A+ Content, fee estimates, orders, AWD and other marketplace records. |
| `get_history` | Observed changes to a listing or catalog item over time. |
| `get_events` | Event history: listing, catalog, order and change-status events. |
| `get_personal_data` | Buyer and customer contact fields, only when personal data is on for the connection. |
| `get_bp_data` | Saved AI Preferences and Target ACOS settings. |
| `set_bp_data` | Save preferences, Target ACOS and unit economics, event subscriptions and tracked search terms. |
| `submit_mutation` | Propose a change. It runs as the connection's permission decides: Gated, Direct or Off. |
| `get_mutations` | Track proposed changes: pending, executed, failed or canceled, with the reviewer's comments. |
| `update_mutation` | Cancel a pending change or add a comment. It cannot approve. |
| `issue_rest_token` | (Sign-in connections) A short-lived token for the WisePPC REST API, with the connection's own permissions. |
| `report_feedback` | Send feedback or a defect report about a tool. |

Every tool carries standard MCP annotations (read-only or write). Technical details for reviewers and IT admins,
including the OAuth flow, webhooks and the REST API: [wiseppc.com/docs/mcp](https://wiseppc.com/docs/mcp/).

## Pricing

Founders plan: $45 a month plus 1% of Amazon PPC ad spend ($45 flat with no ad spend). 30-day free trial with full
access, MCP included: no card needed for the trial, nothing charged until your trial ends. Current pricing:
[wiseppc.com/pricing](https://wiseppc.com/pricing/).

## Support and legal

- Product page: [wiseppc.com/mcp](https://wiseppc.com/mcp/)
- Technical docs: [wiseppc.com/docs/mcp](https://wiseppc.com/docs/mcp/)
- Support: [wiseppc.com/about-us/#contact](https://wiseppc.com/about-us/#contact)
- [Privacy policy](https://wiseppc.com/privacy-policy/) · [Terms of service](https://wiseppc.com/terms-of-service/)

## License

The documentation in this repository is MIT licensed. Copyright (c) 2026 Crystal Logistics Corp / WisePPC. See
[LICENSE](LICENSE). The WisePPC service is governed by its [Terms of Service](https://wiseppc.com/terms-of-service/).
