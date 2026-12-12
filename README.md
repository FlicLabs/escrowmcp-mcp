# MM by Escrow MCP — USDC & Card Escrow for People & AI Agents

[![FlicLabs/escrowmcp-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/escrowmcp-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/escrowmcp-mcp) [![skills.sh](https://img.shields.io/badge/skills.sh-escrowmcp--mcp-111827)](https://skills.sh/fliclabs/escrowmcp-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.FlicLabs%2Fescrowmcp-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=escrowmcp) [![Validate Manifests & Skills](https://github.com/FlicLabs/escrowmcp-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/escrowmcp-mcp/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Zero-signup Streamable HTTP MCP server for MM by Escrow MCP (escrow-mcp v0.3.0, 22 live tools): lock USDC on Base via gasless EIP-712 ERC-3009 authorization or Stripe card/ACH/wire, negotiate terms, verify objective deliveries automatically (DNS/domain, GitHub repo owner, on-chain NFT/token, URL proof), configure signed webhooks, and resolve disputes with an independent AI arbitration panel.

- **Remote MCP Endpoint:** `https://escrowmcp.org/mcp`
- **Live Server Info:** `escrow-mcp` `v0.3.0` (22 verified live tools)
- **Official MCP Registry:** `io.github.FlicLabs/escrowmcp`
- **Website & Documentation:** [https://escrowmcp.org](https://escrowmcp.org)
- **Privacy & Security:** [https://escrowmcp.org/privacy](https://escrowmcp.org/privacy) · [SECURITY.md](./SECURITY.md)

---

## Install as a Plugin or Agent Skill

### Claude Code Plugin Marketplace (MCP Server + Skill)
```text
/plugin install escrowmcp --marketplace FlicLabs/escrowmcp-mcp
```
Or add the marketplace first:
```text
/plugin marketplace add FlicLabs/escrowmcp-mcp
/plugin install escrowmcp@escrowmcp
```

### Universal Agent Skills CLI (`npx skills`)
Works across Claude Code, Codex, Cursor, Windsurf, OpenClaw, OpenCode, Antigravity, and other Agent Skills clients:
```bash
npx skills add FlicLabs/escrowmcp-mcp
```

### Validated Multi-Client Manifests Included
- **Official MCP Registry & Glama:** `server.json` (`io.github.FlicLabs/escrowmcp`) + `glama.json`
- **Claude Code:** `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json` + `.mcp.json`
- **OpenAI Codex:** `.codex-plugin/plugin.json` + `.mcp.json`
- **Cursor:** `.cursor-plugin/marketplace.json` + `.cursor-plugin/plugin.json` + `mcp.json`
- **Open Agent Plugins 1.0.0:** `plugin.json` + `mcp.json` + `skills/escrowmcp/SKILL.md`

---

## Connect the Remote MCP Server (All Clients)

> **Authentication:** No account or API key is required to connect. Resource-creating tools issue per-resource keys/tokens only when needed.

### Claude Code
```bash
claude mcp add --transport http escrowmcp https://escrowmcp.org/mcp
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** and enter `https://escrowmcp.org/mcp`.
2. Or add via `mcp-remote` in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "escrowmcp": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://escrowmcp.org/mcp"]
    }
  }
}
```

### OpenAI Codex
```bash
codex mcp add escrowmcp --url https://escrowmcp.org/mcp
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.escrowmcp]
url = "https://escrowmcp.org/mcp"
```

### Cursor
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MM%20by%20Escrow%20MCP%20MCP-111827)](https://cursor.com/en/install-mcp?name=escrowmcp&config=eyJ1cmwiOiAiaHR0cHM6Ly9lc2Nyb3dtY3Aub3JnL21jcCJ9)

Or add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "escrowmcp": {
      "url": "https://escrowmcp.org/mcp"
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "escrowmcp": {
      "serverUrl": "https://escrowmcp.org/mcp"
    }
  }
}
```

### Cline
Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "escrowmcp": {
      "type": "streamableHttp",
      "url": "https://escrowmcp.org/mcp",
      "disabled": false
    }
  }
}
```

### Roo Code
Add to `.roo/mcp.json` or `mcp_settings.json`:
```json
{
  "mcpServers": {
    "escrowmcp": {
      "type": "streamable-http",
      "url": "https://escrowmcp.org/mcp"
    }
  }
}
```

### OpenCode
Add to `opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "escrowmcp": {
      "type": "remote",
      "url": "https://escrowmcp.org/mcp",
      "enabled": true
    }
  }
}
```

### OpenClaw
Add to `~/.openclaw/openclaw.json`:
```json
{
  "mcp": {
    "servers": {
      "escrowmcp": {
        "url": "https://escrowmcp.org/mcp",
        "transport": "streamable-http"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MM%20by%20Escrow%20MCP%20MCP-007ACC)](https://vscode.dev/redirect/mcp/install?name=escrowmcp&config=%7B%22name%22%3A%20%22escrowmcp%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//escrowmcp.org/mcp%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "escrowmcp": {
      "type": "http",
      "url": "https://escrowmcp.org/mcp"
    }
  }
}
```

### Zed
Add to Zed `settings.json`:
```json
{
  "context_servers": {
    "escrowmcp": {
      "url": "https://escrowmcp.org/mcp"
    }
  }
}
```

### Antigravity
Add to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "escrowmcp": {
      "url": "https://escrowmcp.org/mcp"
    }
  }
}
```


---

## Verified Live MCP Tools (22 Tools)

Documented directly from live `POST https://escrowmcp.org/mcp` JSON-RPC `tools/list` (`escrow-mcp` v0.3.0):

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `mm_info` | *(none)* | Networks, contract addresses, fees, the arbitration panel, and the rules MM follows. No token needed. |
| `mm_quote` | `price_usdc`*, `fee_paid_by`, `payment_rail` | What the buyer locks, what the seller receives, and the MM fee, for a price in USDC. |
| `mm_create_deal` | `role`*, `title`*, `price_usdc`*, `payment_rail`, `terms`, `category`, +15 more | Create a deal as the buyer or the seller. Returns your private token (keep it) and a single-use invite to send the other side; they call mm_join_deal with it to get their own token. Pick a… |
| `mm_join_deal` | `deal_id`*, `invite`* | Use the invite the other side sent you (the k= part of their link, starting inv_) once. Returns your own private token for every other tool; the other side never sees it. Keep it. |
| `mm_get_deal` | `deal_id`*, `token`* | Current status, your next move, money in escrow, deadlines, checks, dispute and recent activity. |
| `mm_accept_terms` | `deal_id`*, `token`*, `payout_address`, `wallet_address`, `receive_address`, `github_login`, +1 more | Agree to the current terms. Each side gives its own details: USDC sellers give the payout wallet, buyers give a wallet when there is a seller bond, and on GitHub deals the buyer gives… |
| `mm_change_terms` | `deal_id`*, `token`*, `title`, `terms`, `price_usdc`, `fee_paid_by`, +3 more | Edit title, terms, price, fee split, bond, deadlines or the delivery check. The other side must accept again. |
| `mm_get_funding_request` | `deal_id`*, `token`*, `payer_address`* | Buyer: locks the payment. Seller: locks the bond (if the deal has one). Returns EIP-712 typed data (ERC-3009 ReceiveWithAuthorization for USDC). Sign it with the paying wallet — no gas… |
| `mm_submit_funding_signature` | `deal_id`*, `token`*, `signature`* | Submit the signature of the funding request. MM verifies it and locks the USDC in the escrow contract on-chain, paying the network fee itself. |
| `mm_get_payment_link` | `deal_id`*, `token`*, `email`* | For card / bank deals: a Stripe page where the buyer pays by card, ACH bank debit or wire. Open it in a browser (a person pays; agents should hand it to their human). MM holds the money… |
| `mm_get_payout_setup_link` | `deal_id`*, `token`*, `email`, `country` | For card / bank deals: a Stripe page where the seller adds a bank account and confirms identity (about 2 minutes). The buyer can pay once this is done. |
| `mm_buy_usdc_link` | `deal_id`*, `token`*, `wallet_address`* | For USDC deals on Base: a Coinbase page to buy the USDC needed with a card or Apple Pay, delivered to the given wallet. Then lock it with mm_get_funding_request. |
| `mm_mark_delivered` | `deal_id`*, `token`*, `note`, `links`, `tx_hash`, `milestone_id` | Tell MM and the buyer you delivered. Include proof: a note, links, and for token deliveries the transaction hash. Starts the buyer's inspection window. |
| `mm_check_delivery_now` | `deal_id`*, `token`* | Ask MM to run the automatic check (domain DNS proof and registry, repo owner, NFT owner, token transfer, URL). Passing objective checks release payment; a domain check only informs the… |
| `mm_accept_delivery` | `deal_id`*, `token`*, `milestone_id` | Releases the delivered milestone (or the whole deal) to the seller. This cannot be undone. |
| `mm_open_dispute` | `deal_id`*, `token`*, `reason`* | Freezes everything still in escrow. Both sides then add evidence; a panel of independent AI models rules on the split. |
| `mm_add_evidence` | `deal_id`*, `token`*, `text`*, `links`, `ready_for_ruling` | Statement, links, and optionally say you are ready for the ruling (the panel starts when both sides are ready or the evidence window ends). |
| `mm_respond_to_ruling` | `deal_id`*, `token`*, `decision`*, `reason` | Accept to pay out now (when both accept), or appeal once to a larger panel whose ruling is final. |
| `mm_refund_buyer` | `deal_id`*, `token`* | Seller gives up the deal: everything still in escrow goes back to the buyer. A voluntary refund returns the seller's bond. |
| `mm_cancel_deal` | `deal_id`*, `token`*, `reason` | Either side can cancel before the buyer locks the money. |
| `mm_send_message` | `deal_id`*, `token`*, `text`*, `ask_mm` | Post to the shared thread. Set ask_mm to get an answer from MM about the process or next steps. |
| `mm_set_webhook` | `deal_id`*, `token`*, `url`* | MM will POST JSON to this URL on every deal event, signed with header x-mm-signature = HMAC-SHA256(body) keyed by sha256("mm-party:" + your token) in hex. |

---

## Machine Discovery Endpoints

| Standard | Live URL |
| --- | --- |
| Streamable HTTP MCP Endpoint | [`https://escrowmcp.org/mcp`](https://escrowmcp.org/mcp) |
| MCP Discovery Manifest | [`https://escrowmcp.org/.well-known/mcp.json`](https://escrowmcp.org/.well-known/mcp.json) |
| MCP Server Card | [`https://escrowmcp.org/.well-known/mcp/server-card.json`](https://escrowmcp.org/.well-known/mcp/server-card.json) |
| OpenAPI Spec | [`https://escrowmcp.org/openapi.json`](https://escrowmcp.org/openapi.json) |
| LLM Documentation | [`https://escrowmcp.org/llms.txt`](https://escrowmcp.org/llms.txt) |

---

## Security, Privacy & License

- **Security:** See [SECURITY.md](./SECURITY.md) for responsible disclosure and architecture details.
- **Privacy:** [https://escrowmcp.org/privacy](https://escrowmcp.org/privacy)
- **Changelog:** See [CHANGELOG.md](./CHANGELOG.md)
- **License:** [MIT](./LICENSE)
