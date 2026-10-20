---
sidebar_position: 3
title: Index freshness
description: How the flat AI-index table stays fresh — the native byte8_horizon_product indexer, its two modes, the horizon:reindex command, and invalidation webhooks.
---

# Index freshness

Magento's catalog is EAV — flexible, but expensive to read in the shapes AI agents want. The Horizon extension solves this by maintaining a **flat AI-index table** (`byte8_horizon_product_index`): denormalised rows with the fields an AI agent actually needs, so `search_products` runs a fast fulltext query instead of EAV joins.

## A native Magento indexer

The table is maintained by a regular Magento indexer, `byte8_horizon_product` (**Horizon AI Product Index** in **System → Tools → Index Management**). It behaves like any core indexer:

- `bin/magento indexer:status byte8_horizon_product` shows whether it is valid or needs a rebuild.
- `bin/magento indexer:reindex byte8_horizon_product` rebuilds it in full. `bin/magento horizon:reindex` is an alias that does the same.
- It supports both indexer modes:

| Mode | How rows are refreshed |
|------|------------------------|
| **Update on Save** (default) | Product, category, stock, review and order saves rewrite the affected rows as part of the save. Agents see the new state on the next call. |
| **Update by Schedule** | Changes are recorded in the indexer changelog (product attributes, category assignments, stock items, reviews, order items) and applied by the `indexer_update_all_views` cron. Recommended for large catalogs and bulk imports: `bin/magento indexer:set-mode schedule byte8_horizon_product`. |

Run a full rebuild after:

- First install (the index starts empty — this step is required).
- Bulk imports or attribute changes via SQL/CLI that bypass Magento's save path while in *Update on Save* mode.
- A module upgrade that changes the index schema (the changelog lists these).

## What's in the index

One row per product with the search-relevant fields denormalised: SKU, name, descriptions, type, price and special price (for configurable, grouped and bundle products the lowest variant price, shown as a "from" price), stock summary, category IDs and breadcrumb names, average rating and review count, units sold in the last 365 days (drives `sort=best_selling`), configurable colour/size options, and the product URL. The fulltext index covers name, SKU, short description and a search-text column with category breadcrumbs, option values and attribute labels, so "men's blue t-shirt" finds a tee assigned only to *Men › Tops › Tees*.

Detail calls (`get_product`) read live from Magento's repositories, so prices, images and attributes in detail responses are never stale.

## Invalidation push (webhooks)

On catalog changes, the extension also notifies the Horizon gateway (fire-and-forget, 3-second timeout, never blocks the save):

```
POST <gateway_url>/webhooks/invalidate
X-Horizon-Key: <store-api-key>

{ "event": "product_updated", "entity_ids": [12345], "timestamp": "2026-09-18T09:00:00Z" }
```

Events: `product_created` / `product_updated` / `product_deleted`, `category_created` / `category_updated` / `category_deleted`, `inventory_updated`, `full_reindex`.

Today the gateway reads your catalog live on every tool call, so there is no gateway-side cache to invalidate — the webhook exists as groundwork for a **response cache layer (coming soon)**. Wiring it up now means you get caching benefits automatically when that ships. See the [webhook reference](/docs/api/webhooks).

## When AI sees stale data

- **Search results** in *Update on Save* mode: fresh as of the last save — effectively real-time for normal admin saves; stale after SQL-level bulk changes until you run a full reindex.
- **Search results** in *Update by Schedule* mode: as fresh as the last indexer cron run (typically one minute).
- **Product detail / inventory / orders / reviews / shipping estimates**: read live from Magento on every call — never stale.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| New product not visible to `search_products` | Added via import/SQL that bypassed the save path — run `bin/magento indexer:reindex byte8_horizon_product`. |
| Search index empty after install | The first full rebuild hasn't run. |
| Old price in *search results* (detail is correct) | Same as above — rebuild; detail calls always read live. |
| Index Management shows **Reindex required** | Normal after a bulk change in *Update on Save* mode — run the rebuild. In schedule mode, check `bin/magento cron:run` is scheduled. |
