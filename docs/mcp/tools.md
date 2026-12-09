---
sidebar_position: 3
title: Tools reference
description: Every MCP tool the Horizon gateway exposes, with arguments, response shape, and worked examples.
---

# MCP tools reference

The gateway ships eleven tools (plus `ping`) out of the box. Each is intentionally narrow and ecommerce-shaped — agents shouldn't have to compose half a dozen calls to answer *"is SKU X in stock and how much is it?"*.

All tools share these behaviours:

- Per-store scope — the API key sent as `Authorization: Bearer <key>` decides which store the call targets.
- Logged to usage tracking (visible in [Usage analytics](/docs/stores/usage-analytics)).
- Counted against your monthly call quota (`ping` and `list_stores` are free).
- List tools are paginated with `limit` + `page` (1-based) and return `total_count`, `page`, `page_size` alongside the rows.

## `ping`

Connectivity verification. Doesn't touch Magento, doesn't count against quota.

| Argument | Type | Notes |
|----------|------|-------|
| `message` | string (optional) | Echoed back in the response. |

**Returns:** `"pong"` (no message) or `"pong: <message>"`.

Use this in your client's startup probe to confirm transport + auth before issuing real tool calls.

## `list_stores`

Returns the store your API key is bound to (name + base URL). Useful for confirming which store a session is talking to. No arguments.

## `search_products`

Free-text + filter search over the AI product index.

| Argument | Type | Notes |
|----------|------|-------|
| `query` | string (optional) | Free-text. Matches name, SKU, short description, category breadcrumbs, configurable option values and attribute labels, with shopper synonyms (t-shirt → tee, trousers → pants, …). Omit or pass `*` to browse — useful with `sort`. |
| `limit` | int (optional) | Default 10, capped at 50. |
| `page` | int (optional) | 1-based page number. |
| `category_id` | int (optional) | Filter to a category subtree. |
| `product_type` | string (optional) | `simple`, `configurable`, `bundle`, … |
| `in_stock_only` | bool (optional) | `true` to limit to in-stock products. |
| `sort` | string (optional) | `best_selling` (units sold in the last 365 days, excluding cancelled/refunded), `top_rated` (approved reviews), `price_asc`, `price_desc`. Default is relevance. |

**Returns:** `{ products: ProductSummary[], total_count, page, page_size }` where each `ProductSummary` is:

```json
{
  "id": 12345,
  "sku": "ABC-123",
  "name": "Acme Hiking Jacket",
  "product_type": "configurable",
  "price": 199.0,
  "currency": "GBP",
  "in_stock": true,
  "url_path": "acme-hiking-jacket",
  "url": "https://shop.acme.example/acme-hiking-jacket.html",
  "rating_avg": 4.6,
  "review_count": 12,
  "sold_qty": 39,
  "options": [
    { "code": "color", "label": "Color", "values": ["Black", "Navy"] },
    { "code": "size", "label": "Size", "values": ["S", "M", "L"] }
  ]
}
```

For configurable, grouped and bundle products `price` is the lowest variant price (a "from" price) and `options` lists the selectable attributes; `options` is empty for simple products. For full detail (description, images, attributes), pass the SKU or ID to `get_product`.

## `get_product`

Full product detail by SKU or numeric ID.

| Argument | Type | Notes |
|----------|------|-------|
| `identifier` | string | Product SKU (preferred) or numeric product ID. |

**Returns:** a `ProductDetail`:

```json
{
  "id": 12345,
  "sku": "ABC-123",
  "name": "Acme Hiking Jacket",
  "product_type": "simple",
  "description": "Lightweight ...",
  "short_description": "Lightweight 3-season jacket.",
  "price": 199.0,
  "special_price": 149.0,
  "currency": "GBP",
  "in_stock": true,
  "qty": 42.0,
  "url_path": "acme-hiking-jacket",
  "url": "https://shop.acme.example/acme-hiking-jacket.html",
  "images": [
    { "url": "https://shop.acme.example/media/...jpg", "label": "Front", "position": 1, "is_main": true }
  ],
  "categories": [
    { "id": 4, "name": "Outdoor", "url_path": "outdoor" }
  ],
  "attributes": [
    { "code": "color", "label": "Color", "value": "Black" }
  ],
  "rating_avg": 4.6,
  "review_count": 12,
  "sold_qty": 39,
  "options": []
}
```

## `get_reviews`

Approved customer reviews for a product.

| Argument | Type | Notes |
|----------|------|-------|
| `sku` | string | Product SKU. |
| `limit` | int (optional) | Default 5, capped at 20. |
| `page` | int (optional) | 1-based. |

**Returns:** `{ sku, product_name, rating_avg, review_count, reviews: [...], total_count, page, page_size }` — each review carries `title`, `text`, `nickname`, `rating` and `created_at`. Only reviews approved in Magento admin are included.

## `get_categories`

Walk the category tree.

| Argument | Type | Notes |
|----------|------|-------|
| `parent_id` | int (optional) | Root categories if omitted. |
| `max_depth` | int (optional) | Levels to descend. Default 3, capped at 5. |

**Returns:** `{ categories: Category[], total_count }` — each `Category` node carries `id`, `name`, `url_path`, `parent_id`, `level`, `product_count`, and nested `children`.

Use this to ground a recommendation in your actual taxonomy rather than letting the agent invent category names.

## `get_inventory`

Stock levels by SKU and MSI source. One row per (SKU, source) pair.

| Argument | Type | Notes |
|----------|------|-------|
| `sku` | string (optional) | Filter by SKU (partial match). |
| `in_stock_only` | bool (optional) | Only in-stock rows. |
| `source_code` | string (optional) | Filter by MSI source (e.g. `default`, `warehouse_eu`). |
| `limit` | int (optional) | Default 20, capped at 50. |
| `page` | int (optional) | 1-based. |

**Returns:** `{ items: InventoryItem[], total_count, page, page_size }`:

```json
{
  "sku": "ABC-123",
  "product_name": "Acme Hiking Jacket",
  "qty": 35.0,
  "is_in_stock": true,
  "manage_stock": true,
  "source_code": "default"
}
```

An agent needing a total across sources sums the rows for the SKU; the per-source rows are useful when suggesting a fulfilment region.

## `estimate_shipping`

Delivery availability and live carrier rates for a destination, computed on a throwaway quote in Magento — nothing is saved to the store.

| Argument | Type | Notes |
|----------|------|-------|
| `country` | string | ISO 3166-1 alpha-2 country code, e.g. `GB`. |
| `postcode` | string (optional) | Needed for carriers that price by postcode. |
| `region` | string (optional) | Region / state code where the carrier needs it. |
| `city` | string (optional) | |
| `sku` | string (optional) | Product to quote. Omit for a destination-only check. |
| `qty` | number (optional) | Default 1, capped at 100. |

**Returns:** `ships_to` (whether the store delivers to that country), `requires_shipping`, `methods[]` (carrier and method titles, `price`, transit days, `delivery_days` and an `estimated_delivery` date range when the merchant has configured [Delivery Estimates](/docs/magento-extension/configuration#delivery-estimates) and shows dates; `estimate_format` is `days` when they show day counts only), `unavailable[]` (carriers that declined with their message), `free_shipping_from` and `free_shipping_reason` (threshold or cart rule), `currency`, `subtotal`, `handling_days` plus the `handling_min_days` / `handling_max_days` range and `extended_handling` for the quoted product (module 1.10+).

## `create_cart_link`

Puts products together for a shopper and returns a link. When the shopper opens the link, the products are added to **their own basket** on the store and they land on the basket page, where they check out and pay as usual. Needs extension **1.12 or later**; available with the read key and the write key.

The agent never touches a basket, reserves stock or places an order. The call only asks the store to check the lines and keep them behind the link.

| Argument | Type | Notes |
|----------|------|-------|
| `items` | array | The complete basket, 1 to 20 lines. |
| `items[].sku` | string | Exact SKU from `search_products` or `get_product`. |
| `items[].qty` | number (optional) | Default 1, capped at 99. |
| `items[].options` | object (optional) | For a configurable product: option code to chosen value as listed in the product's `options`, e.g. `{"size": "M", "color": "Blue"}`. A variant's own SKU also works. |

**Returns:** `ok`, and when every line can be bought as described: `url` (the link for the shopper), `expires_at` (seven days), `lines[]` (`sku`, `name`, `qty`, `unit_price`, `row_total`, `options`), `subtotal` and `currency`. Prices are catalogue prices: before delivery, and before any discount or customer price the store applies in the basket. Use `estimate_shipping` for delivery cost.

When a line cannot be bought (unknown or disabled product, out of stock, an option missing or not offered), `ok` is `false`, `problems[]` says why per line (`line`, `sku`, `message`) and no link is made. Fix the list and call again.

- **Changing a basket:** call again with the full new list and give the shopper the new link.
- **Opening a link twice** in the same browser session adds the products once.
- **Bundles, grouped products and products with required custom options** are refused; give the shopper the product page link instead.
- **Switching it off:** **Stores → Configuration → Byte8 → Horizon → General Settings → Basket Links for AI Agents**. The tool then answers that the merchant has switched basket links off.
- **What you see:** orders that include a product from a link are counted in the dashboard under **Assistant → Sales from the chat and agents**, marked "Agent link".

## `get_store_info`

Everything an agent needs to answer "where are you, do you ship to me, how can I pay, what's your returns policy?". No arguments.

**Returns:** `store` (name, phone, hours, email, address, VAT number, currency, locale, base URL), `ships_to` (country list or `worldwide`), `shipping_methods[]` and `payment_methods[]` (active carriers and payment methods), `shipping` (1.5+: `free_shipping_from` — the basket value from which delivery is free for the store's own country, resolved from the Free Shipping method, a carrier's own minimum or the first zero-priced table-rate row, DHL Paket included — with the carrier it belongs to, and `minimum_order` from checkout's minimum order amount), `tax` (whether prices include tax, display modes, the address tax is calculated on, and the rates in use per country, region and product class) and `pages[]` — the merchant's policy pages as plain text, chosen in Magento admin under **Knowledge Pages**; each has `published` and a `url`, which is `null` for a hand-picked page that is disabled in Magento (assistant-only knowledge, 1.7+).

## `search_faq`

The merchant's own FAQ answers, written in the Horizon dashboard (**Store → FAQ**) and searched rather than dumped: only the best matches come back. Available on every store, no Magento call involved.

| Argument | Type | Notes |
|----------|------|-------|
| `query` | string | Key words of the question, in the shopper's language and the store's. |
| `limit` | integer (optional) | Default 3, max 5. |

**Returns:** `matches[]` (`question`, `answer`, `category`), best first — the merchant's approved wording, to be quoted faithfully — and `total_entries`, the number of enabled entries the store keeps. `0` means the merchant maintains no FAQ here; fall back to `get_store_info`'s policy pages. An empty `matches` with a non-zero total means nothing written covers the question.

## Write tools

`save_cms_page` and the write-key model are described on their own page: [Write tools](/docs/mcp/write-tools).

## Integration diagnostics

The `integration_*` tools and the diagnostics key (`hzd_…`) for troubleshooting installed integrations such as the PlentyONE connector are described on their own page: [Integration diagnostics](/docs/mcp/diagnostics).

## `search_content`

Keyword search over the store's editorial content: CMS pages and blog posts (buying guides, how-tos, comparisons, FAQs). Blog posts come from Magefan Blog when it is installed; other blog modules can be added as providers.

| Argument | Type | Notes |
|----------|------|-------|
| `query` | string (optional) | Keywords matched against titles and bodies. Omit for the newest items. |
| `limit` | number (optional) | Default 10, max 20. |
| `content_type` | string (optional) | `page` (CMS pages) or `post` (blog posts). Default: both. |

**Returns:** `items[]` (`type`, `id`, `title`, `url`, `excerpt`, `published_at`) best match first, `terms` (the words actually searched) and `sources[]` — the content types this store exposes. An empty `sources` list means the store publishes no searchable content of that type, which is different from a search with no hits.

Requires module 1.4 or newer; older modules answer 404.

## `get_content`

One page or post as plain text.

| Argument | Type | Notes |
|----------|------|-------|
| `content_type` | string | `page` or `post`, from a `search_content` result. |
| `identifier` | string | The item's `id` (URL key) from a `search_content` result. |

**Returns:** `type`, `id`, `title`, `url`, `content` (plain text, CMS directives rendered), `published_at`, and `truncated` when the body was cut at the module's 20,000-character cap.

## `get_orders`

List orders with filters.

| Argument | Type | Notes |
|----------|------|-------|
| `status` | string (optional) | `pending`, `processing`, `complete`, `canceled`, … |
| `customer_email` | string (optional) | Filter by customer (partial match). |
| `from_date` | string (optional) | `YYYY-MM-DD`. |
| `to_date` | string (optional) | `YYYY-MM-DD`. |
| `limit` | int (optional) | Default 20, capped at 50. |
| `page` | int (optional) | 1-based. |

**Returns:** `{ orders: OrderSummary[], total_count, page, page_size }` — each with `entity_id`, `increment_id`, `status`, `state`, `grand_total`, `currency`, `customer_email`, `customer_name`, `item_count`, `created_at`, `updated_at`.

For full detail pass the increment ID to `get_order`.

## `get_order`

Full detail for a single order.

| Argument | Type | Notes |
|----------|------|-------|
| `identifier` | string | Order increment ID (e.g. `"100000001"`) or entity ID. |

**Returns:** an `OrderDetail` — line items (`sku`, `name`, `qty_ordered`, `price`, `row_total`), totals (`subtotal`, `tax_amount`, `shipping_amount`, `discount_amount`, `grand_total`), billing/shipping addresses, `payment_method`, `shipping_method`, `status`, `state`, timestamps, plus:

- `payment` — `status` (`paid`, `partially_paid`, `authorized`, `unpaid`, `awaiting_payment`, `payment_review`, `refunded`, `partially_refunded`, `canceled`, `free`), `total_paid`, `total_due`, `total_refunded`, `refunded_online`, `refunded_offline`, `amount_authorized`, `paid_at`. `authorized` is the authorise-now-capture-on-dispatch position PayPal, wallet, card and buy-now-pay-later integrations leave an order in: approved and reserved, nothing captured yet (module 1.9+; older modules report it as `unpaid`). `awaiting_payment` means an offline method such as bank transfer is still outstanding.
- `invoices[]` and `refunds[]` (credit memos) with increment IDs, dates, states and totals; `canceled_at` when the order was cancelled.
- `shipments[]` with carrier and tracking numbers, `fulfilment_status` (`unshipped`, `partially_shipped`, `shipped`), `shipped_at`.
- `delivery_estimate` — earliest and latest arrival dates computed by the Magento module from the merchant's handling time and per-carrier transit times, with `is_late` set when the latest date has passed without a shipment. `delivery_days` says which days were counted (`mon_fri`, `mon_sat`, `calendar`); when the merchant shows day counts only, `estimate_format` is `days` and the dates are omitted while `is_late` is still computed. `handling_min_days` / `handling_max_days` give the handling range, the longest among the order's items; `extended_handling` is true when a product with [its own handling time](/docs/magento-extension/configuration#products-with-their-own-handling-time) holds the order back (`extended_handling_skus`), and such an order can be `days` in a store that otherwise sends dates (module 1.10+).
- `last_comment` — the most recent customer-visible order comment.

Useful for *"where's my order?"* self-service flows.

## `get_customers`

Customer search.

| Argument | Type | Notes |
|----------|------|-------|
| `query` | string (optional) | Matches email, first name, or last name. |
| `group_name` | string (optional) | Filter by group (e.g. `General`, `Wholesale`). |
| `active_only` | bool (optional) | Only active accounts. |
| `limit` | int (optional) | Default 20, capped at 50. |
| `page` | int (optional) | 1-based. |

**Returns:** `{ customers: CustomerSummary[], total_count, page, page_size }` — each with `id`, `email`, `firstname`, `lastname`, `group_name`, `is_active`, `created_at`, plus order stats (`total_orders`, `total_spent`).

## Worked example: "is SKU X in stock and how much?"

A single agent turn becomes two tool calls:

```
get_product(identifier: "ABC-123")
  → price, special_price, currency, in_stock, qty

get_inventory(sku: "ABC-123")
  → per-source stock breakdown
```

## Rate limits

Per-tenant monthly call quotas are tier-driven (see [pricing](https://byte8.io/products/horizon#pricing)). Plans are soft-capped — requests keep serving past quota and the excess is tracked in [usage analytics](/docs/stores/usage-analytics). Only accounts with a hard cap set by arrangement are rejected at quota.
