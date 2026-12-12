---
name: escrowmcp
description: >-
  Zero-signup Streamable HTTP MCP server for MM by Escrow MCP (escrow-mcp v0.3.0, 22 live tools): lock USDC on Base via gasless EIP-712 ERC-3009 authorization or Stripe card/ACH/wire, negotiate terms, verify objective deliveries automatically (DNS/domain, GitHub repo owner, on-chain NFT/token, URL proof), configure signed webhooks, and resolve disputes with an independent AI arbitration panel.
license: MIT
compatibility: Streamable HTTP MCP client (https://escrowmcp.org/mcp)
metadata:
  author: FlicLabs / Escrow MCP
  version: "1.0.0"
  homepage: https://escrowmcp.org
  repository: https://github.com/FlicLabs/escrowmcp-mcp
---

# MM by Escrow MCP MCP Server (`escrow-mcp` v0.3.0)

Use this skill whenever the user needs capabilities provided by **MM by Escrow MCP** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://escrowmcp.org/mcp`
- **Website / Docs:** https://escrowmcp.org
- **Official MCP Registry ID:** `io.github.FlicLabs/escrowmcp`

Authentication: **No account or API key required** to connect; resource-creating tools return scoped per-resource tokens/keys where applicable.

```bash
claude mcp add --transport http escrowmcp https://escrowmcp.org/mcp
```

## 2. Live MCP Tools (22 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `mm_info` | *(none)* | Networks, contract addresses, fees, the arbitration panel, and the rules MM follows. No token needed. |
| `mm_quote` | `price_usdc`*, `fee_paid_by`, `payment_rail` | What the buyer locks, what the seller receives, and the MM fee, for a price in USDC. |
| `mm_create_deal` | `role`*, `title`*, `price_usdc`*, `payment_rail`, `terms`, `category`, +15 more | Create a deal as the buyer or the seller. Returns your private token (keep it) and a single-use invite to send the other side; they call mm_join_deal with it to get their own… |
| `mm_join_deal` | `deal_id`*, `invite`* | Use the invite the other side sent you (the k= part of their link, starting inv_) once. Returns your own private token for every other tool; the other side never sees it. Keep it. |
| `mm_get_deal` | `deal_id`*, `token`* | Current status, your next move, money in escrow, deadlines, checks, dispute and recent activity. |
| `mm_accept_terms` | `deal_id`*, `token`*, `payout_address`, `wallet_address`, `receive_address`, `github_login`, +1 more | Agree to the current terms. Each side gives its own details: USDC sellers give the payout wallet, buyers give a wallet when there is a seller bond, and on GitHub deals the buyer… |
| `mm_change_terms` | `deal_id`*, `token`*, `title`, `terms`, `price_usdc`, `fee_paid_by`, +3 more | Edit title, terms, price, fee split, bond, deadlines or the delivery check. The other side must accept again. |
| `mm_get_funding_request` | `deal_id`*, `token`*, `payer_address`* | Buyer: locks the payment. Seller: locks the bond (if the deal has one). Returns EIP-712 typed data (ERC-3009 ReceiveWithAuthorization for USDC). Sign it with the paying wallet —… |
| `mm_submit_funding_signature` | `deal_id`*, `token`*, `signature`* | Submit the signature of the funding request. MM verifies it and locks the USDC in the escrow contract on-chain, paying the network fee itself. |
| `mm_get_payment_link` | `deal_id`*, `token`*, `email`* | For card / bank deals: a Stripe page where the buyer pays by card, ACH bank debit or wire. Open it in a browser (a person pays; agents should hand it to their human). MM holds… |
| `mm_get_payout_setup_link` | `deal_id`*, `token`*, `email`, `country` | For card / bank deals: a Stripe page where the seller adds a bank account and confirms identity (about 2 minutes). The buyer can pay once this is done. |
| `mm_buy_usdc_link` | `deal_id`*, `token`*, `wallet_address`* | For USDC deals on Base: a Coinbase page to buy the USDC needed with a card or Apple Pay, delivered to the given wallet. Then lock it with mm_get_funding_request. |
| `mm_mark_delivered` | `deal_id`*, `token`*, `note`, `links`, `tx_hash`, `milestone_id` | Tell MM and the buyer you delivered. Include proof: a note, links, and for token deliveries the transaction hash. Starts the buyer's inspection window. |
| `mm_check_delivery_now` | `deal_id`*, `token`* | Ask MM to run the automatic check (domain DNS proof and registry, repo owner, NFT owner, token transfer, URL). Passing objective checks release payment; a domain check only… |
| `mm_accept_delivery` | `deal_id`*, `token`*, `milestone_id` | Releases the delivered milestone (or the whole deal) to the seller. This cannot be undone. |
| `mm_open_dispute` | `deal_id`*, `token`*, `reason`* | Freezes everything still in escrow. Both sides then add evidence; a panel of independent AI models rules on the split. |
| `mm_add_evidence` | `deal_id`*, `token`*, `text`*, `links`, `ready_for_ruling` | Statement, links, and optionally say you are ready for the ruling (the panel starts when both sides are ready or the evidence window ends). |
| `mm_respond_to_ruling` | `deal_id`*, `token`*, `decision`*, `reason` | Accept to pay out now (when both accept), or appeal once to a larger panel whose ruling is final. |
| `mm_refund_buyer` | `deal_id`*, `token`* | Seller gives up the deal: everything still in escrow goes back to the buyer. A voluntary refund returns the seller's bond. |
| `mm_cancel_deal` | `deal_id`*, `token`*, `reason` | Either side can cancel before the buyer locks the money. |
| `mm_send_message` | `deal_id`*, `token`*, `text`*, `ask_mm` | Post to the shared thread. Set ask_mm to get an answer from MM about the process or next steps. |
| `mm_set_webhook` | `deal_id`*, `token`*, `url`* | MM will POST JSON to this URL on every deal event, signed with header x-mm-signature = HMAC-SHA256(body) keyed by sha256("mm-party:" + your token) in hex. |

## 3. Recommended Workflows

1. Check MM escrow networks, contract addresses, fees, and quote a 250 USDC Base deal.
2. Create a new buyer/seller escrow deal with an objective GitHub repo or domain DNS delivery check.
3. Inspect deal status, generate a gasless EIP-712 ERC-3009 funding request, or register a signed webhook.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://escrowmcp.org/agents and https://escrowmcp.org/privacy.
