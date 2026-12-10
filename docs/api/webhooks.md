---
sidebar_position: 2
title: Webhooks
description: The two kinds of webhook in Horizon. Catalog invalidation from the Magento extension to the gateway, and site issue events from Horizon to your own tools.
---

# Webhooks

Horizon uses webhooks in two directions:

- **From your Magento store to the Horizon gateway**, to tell the gateway when catalog data changes. The Magento extension fires these automatically whenever **Gateway URL** is configured; this page describes them so you can debug what is sent.
- **From Horizon to an address of yours**, when shoppers report a fault on your site. You set this one up yourself; see [Site issue webhook](#site-issue-webhook) below.

## Catalog invalidation

### Endpoint

```
POST https://horizon.byte8.io/webhooks/invalidate
```

### Auth

The Magento extension signs the call with the per-store API key, sent as `X-Horizon-Key`. The gateway resolves the store record from that header and scopes the event to that store.

### Payload

```json
{
  "event": "product_updated",
  "entity_ids": [12345, 12346],
  "timestamp": "2026-09-18T09:00:00Z"
}
```

| Field | Notes |
|-------|-------|
| `event` | One of `product_created`, `product_updated`, `product_deleted`, `category_created`, `category_updated`, `category_deleted`, `inventory_updated`, `full_reindex`. |
| `entity_ids` | Affected product/category IDs. Empty for `full_reindex`. |
| `timestamp` | ISO-8601 UTC time of the change in Magento. |

### Response

`200 OK` with `{ "status": "ok", "message": "..." }` — fire-and-forget.

### What the gateway does with it

Today: acknowledges and logs the event. The gateway currently reads your catalog live on every tool call, so there is no response cache to invalidate yet — a gateway-side **response cache (coming soon)** will use these events for instant invalidation. Keeping the Gateway URL configured now means caching benefits arrive automatically when that ships.

### Failure mode

If the gateway is briefly unreachable (deploy in progress, DNS hiccup), the extension logs a warning and moves on — no retry, and the save on the Magento side is never blocked. Since tool calls read live data, a missed webhook has no correctness impact today.

## Site issue webhook

Horizon posts a signed JSON message to an `https://` address of yours when a [site issue](/docs/site-issues) opens, when more shoppers have reported it, and when it closes. Use it to open and resolve incidents in your own monitoring or incident tool.

Set it per store in the **Webhook** card at the bottom of the store's **Site issues** page. The payload, the `X-Horizon-*` headers, the signature check with code samples and the retry schedule are documented under [Site issues → Webhook](/docs/site-issues#webhook).

## More events (coming soon)

Two more messages to a merchant address are on the [roadmap](https://byte8.io/products/horizon):

- When agents search for something with zero matching results (missing-inventory opportunity).
- On quota thresholds (80% / 100%).

Not shipped yet.

## Debugging catalog invalidation

If you suspect invalidations aren't firing:

1. **Magento side.** Check `var/log/system.log` for warnings from the Horizon webhook notifier (`Byte8\Horizon\Model\Webhook\Notifier`) — failures log the gateway response code. Is **Gateway URL** set in admin config?
2. **Cross-check freshness.** Save a product in admin, then ask the agent for it via `get_product` — detail reads are live, so stale detail data points at an API-key or connectivity problem rather than webhooks. Stale *search* results point at the [index](/docs/magento-extension/indexer) instead.
