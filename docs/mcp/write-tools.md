---
sidebar_position: 4
title: Write tools
description: Let an AI agent change your store through Horizon — a separate write key with scopes, a preview before every write, and a full list of changes.
keywords: [mcp write tools, agent writes, cms page, write key, dry run, audit trail, magento ai agent]
---

# Write tools

Every Horizon tool described so far reads. Write tools let an agent **change** the store: CMS pages, products (one or many), categories and product attributes today, order actions next. They are built so that handing an agent write access is a decision you can make per scope, watch, and undo.

## How it is kept safe

**A second key.** The API key you paste into Magento only reads, even if it leaks. Writes need a separate **write key** (`hzw_…`) issued on the store's page in the dashboard under **Agent write access**. The write key also reads, so an agent needs only one bearer.

**Scopes on both sides.** When you issue the key you choose scopes: `cms:write` (CMS pages), `catalog:write` (products, prices, stock, categories, attributes), `sales:write` (invoices, shipments; not served yet). The gateway only lists write tools to a session whose key carries the scope. The Magento extension keeps its own copy, set under *Stores › Configuration › Byte8 › Horizon › Write Scopes*, and refuses any write outside it. Both must agree; the store page shows what Magento reports after a Test connection.

**Preview, then confirm.** A write tool called without `confirm` returns the change set, field by field, before and after, and saves nothing. The agent reviews it and calls again with the identical arguments and `confirm: true` within ten minutes. The gateway remembers the previewed arguments, so a confirmation can never apply something that was not previewed. You can switch the requirement off per store, but we recommend leaving it on.

**Everything is recorded.** Every call, preview or applied or refused, appears under **Changes** on the store page: when, which tool, what entity, the before/after diff and the arguments the agent sent.

**Revoke at any time.** Revoking the write key makes the store read-only for agents immediately. Reads with the normal key are unaffected.

## Setting it up

1. On the store's page in the dashboard, under **Agent write access**, tick the scopes and click **Issue write key**. Copy the key; it is shown once.
2. In Magento admin, *Stores › Configuration › Byte8 › Horizon*: paste the key into **Write Key** and tick the same scopes under **Write Scopes**. Requires extension 1.5 or newer.
3. Back in the dashboard, run **Test connection**. The card confirms Magento has the key and lists the scopes it grants.
4. Connect the agent to `https://horizon.byte8.io/mcp` with `Authorization: Bearer <write key>` instead of the read key. The write tools now appear in its tool list.

## `save_cms_page`

Scope `cms:write`. Creates or updates one CMS page.

| Argument | Type | Notes |
|----------|------|-------|
| `id` | number (optional) | Existing page id to update. |
| `identifier` | string (optional) | URL key. Updates the page with this identifier when it exists, otherwise creates it (`title` then required). |
| `title`, `content`, `content_heading` | string (optional) | `content` is HTML. Omitted fields are left as they are. |
| `meta_title`, `meta_description`, `meta_keywords` | string (optional) | |
| `is_active` | boolean (optional) | New pages are created **disabled** unless this is `true`, so a person publishes. |
| `store_ids` | number[] (optional) | Store view ids; `0` = all (default for new pages). |
| `confirm` | boolean (optional) | Omit to preview. `true` applies the change previewed with the same arguments. |

**Returns:** `action` (`create` / `update`), `dry_run`, `saved`, `noop` (nothing would change), `entity_id`, `identifier`, `title`, `is_active`, `url`, `changes[]` (`field`, `before`, `after`) and, on a preview, `next_step`.

A typical agent exchange:

1. `save_cms_page { identifier: "faq", content: "<h2>…</h2>…" }` → preview with one `content` change, nothing saved.
2. `save_cms_page { identifier: "faq", content: "<h2>…</h2>…", confirm: true }` → `saved: true`.

Refusals come back as tool errors with the extension's reason: validation (missing title, bad identifier), conflict (identifier exists on an explicit create), scope not granted, or a missing write key.

## Catalog tools (`catalog:write`)

Extension 1.5 or newer. Besides the scope, three settings under *Stores › Configuration › Byte8 › Horizon › Agent Writes* bound what an agent may do; the store page shows them after a Test connection:

| Setting | Default | Effect |
|---------|---------|--------|
| **Writable Product Attributes** | empty | Attribute codes an agent may set under `attributes` (for example `color, size, manufacturer`). The core fields listed below are always writable. |
| **Max Price Change (%)** | 50 | A `price` or `special_price` that moves the current value by more than this in one write is refused. 0 disables the cap. |
| **Max Products Per Bulk Write** | 50 | Most SKUs one `update_products` call may touch. |

Everything an agent creates (products, categories, attributes' options excepted) starts **disabled**, so a person reviews and publishes in admin. Nothing is deleted through Horizon.

### `save_product`

Creates or updates one product by `sku`.

| Argument | Notes |
|----------|-------|
| `sku` | Required. A known SKU is updated; an unknown one is created (then `name` and `price` are required). |
| `name`, `description`, `short_description`, `weight`, `url_key`, `meta_title`, `meta_keyword`, `meta_description` | Core fields, always writable. Omitted fields are left as they are. |
| `price`, `special_price`, `special_from_date`, `special_to_date` | Subject to the price cap on update. Dates are `YYYY-MM-DD`. |
| `status` | `enabled` or `disabled`. New products are `disabled` unless set. |
| `visibility` | `not_visible`, `catalog`, `search`, `catalog_search`. |
| `website_ids`, `category_ids` | Replace the current assignment. |
| `stock` | `{ qty, is_in_stock, source_code }`. Without `source_code` the SKU's existing inventory source is used (or `default`). `qty` alone sets `is_in_stock` to `qty > 0`. |
| `attributes` | `{ code: value }` for codes on the writable list. Dropdowns accept the option label or id; an unknown label is refused (add it first with `add_attribute_options`). |
| `type`, `attribute_set` | Create only: `simple` (default) or `virtual`; attribute set name (default `Default`). Configurable products are not created through Horizon yet. |
| `confirm` | Omit to preview; `true` applies the previewed change. |

**Returns** the common envelope (`action`, `dry_run`, `saved`, `noop`, `entity_id`, `changes[]`, `next_step`) plus `sku`, `name`, `type_id`, `status`, `url`. Stock changes appear as `stock.qty` / `stock.is_in_stock`; dropdown changes show labels, not ids.

### `update_products`

`items[]`, each with a `sku` and the same fields as `save_product`, at most the store's bulk limit. It **never creates**: an unknown SKU refuses the whole call. Every item is validated first; one invalid item means nothing is changed and the error names the item. Applying happens item by item (Magento has no cross-product transaction), so the result lists `saved` per item and `failed_index` if a save failed part-way; later items are marked `skipped`.

### `save_category`

| Argument | Notes |
|----------|-------|
| `id` | Existing category to update or move. Omit to create. |
| `parent_id` | Create: required (use `get_categories`). Update: moves the category, with its children, under the new parent. |
| `name`, `description`, `url_key`, `meta_title`, `meta_keywords`, `meta_description` | Text fields. |
| `is_active`, `include_in_menu` | New categories are inactive unless `is_active: true`. |
| `display_mode`, `position` | `PRODUCTS`, `PAGE` or `PRODUCTS_AND_PAGE`; sort position among siblings. |

A create under a parent that already has a child with the same name is refused with that child's id. The tree root cannot be edited and categories are never deleted.

### `add_attribute_options`

`attribute_code` plus `options[]` (`label`, optional `sort_order` and `store_labels` keyed by store view id). Only user-defined dropdown and multiselect attributes qualify; system attributes are refused. Labels that already exist, in the admin or any store-view wording, come back as `exists` with their `option_id`, so a retry after a timeout is harmless.

### `create_attribute`

`attribute_code` (lowercase, digits, underscores, max 30), `label`, `type` (`text`, `textarea`, `dropdown`, `multiselect`, `boolean`, `date`), optional `options`, `attribute_set` (default `Default`), `group` (default the set's default group), `scope` (`global`, `website`, `store`) and the storefront flags `is_searchable`, `is_filterable`, `is_visible_on_front`, `used_in_product_listing`, `is_comparable`. Attributes are never required, retyped or deleted. The new code is **not** writable by agents until you add it to **Writable Product Attributes**.

## What is not written

Write tools never touch orders' money (refunds stay a human action), never delete, never create configurable products or upload images yet, and never change the store's configuration. Order writes arrive later behind `sales:write`; the Changes list and the preview step apply to them in the same way.
