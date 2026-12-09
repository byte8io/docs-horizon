---
sidebar_position: 1
title: What is Horizon?
description: A hosted MCP gateway that makes your Magento 2 catalog discoverable to AI agents like Claude and ChatGPT.
slug: /
---

# What is Horizon?

**Horizon is an MCP (Model Context Protocol) gateway for Magento 2.** It puts a thin, AI-friendly interface in front of your store so Claude, ChatGPT, agent frameworks, and any other MCP-aware client can search products, read inventory, look up orders, and quote real prices in real time.

## How it's wired

Two pieces:

1. **A thin Magento extension** (`byte8/module-horizon`) installs into your store via Composer. It mounts a small REST API under `/horizon/*` and maintains a flat AI-friendly product index — denormalised out of Magento's EAV so AI agents read fast, focused rows.
2. **The hosted MCP gateway** at [`horizon.byte8.io`](https://horizon.byte8.io) terminates the MCP protocol at `/mcp` (Streamable HTTP via [rmcp](https://github.com/modelcontextprotocol/rust-sdk)), authenticates the agent, fetches data from your store using the API key you paste in once, and returns AI-shaped responses.

You don't run anything long-lived. Install the extension, paste the key, connect Claude.

## What you can do with it

Out of the box, agents get eleven tools that map cleanly onto a Magento storefront:

| Tool | What an agent uses it for |
|------|---------------------------|
| `search_products` | "Show me black hiking jackets under £200, in stock now." Also ranks best sellers and top-rated products. |
| `get_product` | Full detail for a SKU — descriptions, prices, images, attributes, rating, configurable options. |
| `get_reviews` | Approved customer reviews and the average rating for a SKU. |
| `get_categories` | Walk the category tree to ground a recommendation. |
| `get_inventory` | Read MSI source stock before promising delivery. |
| `estimate_shipping` | Live carrier rates and delivery availability for a SKU to a country and postcode. |
| `create_cart_link` | "Put those two in a basket for me." Returns a link that adds the products to the shopper's own basket; they check out on your store. |
| `get_store_info` | Contact details, ships-to countries, carriers, payment methods, tax settings and policy pages. |
| `get_orders` | Customer self-service: "where's my order?" |
| `get_order` | Drill into a specific increment ID — items, payment, shipments, tracking, delivery estimate. |
| `get_customers` | Look up an account by email or name. |
| `list_stores` | Confirm which store a key is bound to. |

Plus `ping` for connectivity checks. See the [MCP tools reference](/docs/mcp/tools) for the full signature of each.

## The AI Shopping Assistant

Beyond making your catalog visible to *external* AI agents, Horizon ships an **on-site AI Shopping Assistant** — a chat widget on your own storefront that answers product, delivery, policy and order-status questions from your live store, hosted end-to-end by Byte8. One toggle in the dashboard, one toggle in Magento admin. See [AI Shopping Assistant](/docs/assistant).

## Where Horizon fits

- ✅ **Magento 2 / Adobe Commerce stores** with a real catalog and traffic.
- ✅ **B2B and B2C.** One Horizon store maps to one storefront base URL — connect sibling brands or regions as separate stores.
- ✅ **Agency-managed stacks** — one Agency plan covers up to 15 stores.
- ⚠️ **Magento 1** is not supported.
- ⚠️ **Headless / non-Magento storefronts** — out of scope for now.

## Where to start

| You want to... | Go to |
|---|---|
| Get a store connected in under 30 min | [Quick start](/docs/getting-started/quick-start) |
| Install the Magento extension | [Install the extension](/docs/magento-extension/install) |
| Understand the MCP gateway shape | [MCP overview](/docs/mcp/overview) |
| Connect Claude / Claude Desktop | [Connecting Claude](/docs/mcp/connecting-claude) |
| Put an AI assistant on your storefront | [AI Shopping Assistant](/docs/assistant) |
| Rotate or revoke a leaked API key | [API keys](/docs/stores/api-keys) |
| Diagnose a failed tool call | [Troubleshooting](/docs/troubleshooting) |

## Pricing

Usage-based on store count and monthly API calls. Quotas are soft caps: the gateway keeps serving past quota and tracks the excess rather than returning `429` to an AI, because invisibility is the whole problem we're solving. Automated overage billing is **coming soon**; until then overage is settled per your plan terms. See [byte8.io/products/horizon](https://byte8.io/products/horizon#pricing) for the live tier matrix.
