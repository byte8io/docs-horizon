---
sidebar_position: 4
title: Write tools
description: Let an AI agent change your store through Horizon — pages, products, orders and customers behind a separate write key with scopes, a preview before every write, and a full list of changes.
keywords: [mcp write tools, agent writes, cms page, write key, dry run, audit trail, magento ai agent, invoice, shipment, customer]
---

# Write tools

Every Horizon tool described so far reads. Write tools let an agent **change** the store: CMS pages, products (one or many), categories and product attributes, order actions (invoice, ship, comment, hold, cancel) and customer records. They are built so that handing an agent write access is a decision you can make per scope, watch, and undo.

## How it is kept safe

**A second key.** The API key you paste into Magento only reads, even if it leaks. Writes need a separate **write key** (`hzw_…`) issued on the store's page in the dashboard under **Agent write access**. The write key also reads, so an agent needs only one bearer.

**Scopes on both sides.** When you issue the key you choose scopes: `cms:write` (CMS pages), `catalog:write` (products, prices, stock, categories, attributes), `sales:write` (invoices, shipments, order comments, hold, cancel), `customers:write` (accounts, addresses, newsletter). The gateway only lists write tools to a session whose key carries the scope. The Magento extension keeps its own copy, set under *Stores › Configuration › Byte8 › Horizon › Write Scopes*, and refuses any write outside it. Both must agree; the store page shows what Magento reports after a Test connection.

**Preview, then confirm.** A write tool called without `confirm` returns the change set, field by field, before and after, and saves nothing. The agent reviews it and calls again with the identical arguments and `confirm: true` within ten minutes. The gateway remembers the previewed arguments, so a confirmation can never apply something that was not previewed. You can switch the requirement off per store, but we recommend leaving it on. Customer writes always preview, whatever the switch says.

**Everything is recorded.** Every call, preview or applied or refused, appears under **Changes** on the store page: when, which tool, what entity, the before/after diff and the arguments the agent sent. Rows written by the customer tools are redacted: names, addresses, dates of birth and tax ids are cut to their first character and emails keep only their domain. The agent itself receives the full response.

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

## Sales tools (`sales:write`)

Extension 1.5 or newer. Every order tool takes `order` (the increment id the customer sees, or the entity id) and answers with the same shape: the common envelope plus `order` (`state`, `status`, `payment_status`, `fulfilment_status`, `total_paid`, `total_due`, `invoices[]`, `shipments[]`), `invoice` and `shipment` documents where relevant, `notified`, and on `fulfil_order` a `failed_step`. On a preview the `order` block is the predicted position after the write.

Two settings under *Agent Writes* shape what agents may do:

| Setting | Default | Effect |
|---------|---------|--------|
| **Allow Shipping Unpaid Orders** | No | `create_shipment` on an order with an amount still due is refused until it is invoiced (or use `fulfil_order`). Switch on for pay-on-invoice flows. |
| **Allow Online Capture** | Yes | Whether an agent-created invoice may capture through the payment provider. Off means agents only record offline captures. |

Money only moves forward. There is no refund, credit memo or order edit tool, and `cancel_order` refuses any order with a payment on it.

### `create_invoice`

| Argument | Notes |
|----------|-------|
| `order` | Required. |
| `items` | `[{ sku, qty }]` for a partial invoice; omit for everything left. A SKU not on the order or a quantity above what is left is refused. |
| `capture` | `online`, `offline` or `none`. Default: online when the payment method can capture and the store allows it, otherwise offline. Asking for online on a method that cannot capture (cheque, bank transfer, purchase order) is refused with `CAPTURE_UNAVAILABLE`. |
| `comment`, `notify` | Comment on the invoice; `notify` emails it to the customer. |

Refused when the order is on hold, cancelled, complete or already fully invoiced (`CANNOT_INVOICE`).

### `create_shipment`

| Argument | Notes |
|----------|-------|
| `order` | Required. |
| `items` | `[{ sku, qty }]` for a partial shipment; omit for everything left. |
| `tracking` | Tracking numbers as plain strings or `{ number, carrier, title }`. `carrier` and `carrier_title` on the call are the defaults; `carrier` is a code such as `ups`, `dhl`, `fedex`, `usps` or `custom`. |
| `comment`, `notify` | `notify` emails the shipment with its tracking. |

Refused on unpaid orders (`UNPAID`) unless the store allows it, and when the order is on hold, cancelled, virtual or fully shipped (`CANNOT_SHIP`).

### `fulfil_order`

The arguments of `create_invoice` plus `tracking`, `carrier` and `carrier_title`. With an offline or no capture the invoice and shipment are written in one database transaction, so a refused shipment leaves no invoice behind. An online capture cannot be undone at the payment provider, so that path runs in order: if the shipment then fails, the result carries `failed_step: "shipment"` and the invoice stands.

### `add_order_comment`

`order`, `comment` (max 2000 characters), `visible_to_customer` (default false, an internal note) and `notify` (emails the comment, which makes it visible).

### `hold_order` / `unhold_order`

`order` and an optional internal `comment`. A held order cannot be invoiced, shipped or cancelled until released; `unhold_order` restores the state it had before.

### `cancel_order`

`order`, optional `comment` and `notify` (emails the comment). Refused with `REFUND_REQUIRED` when anything has been paid, and with `CANNOT_CANCEL` when the order is on hold, complete, closed or already cancelled.

## Customer tools (`customers:write`)

Extension 1.5 or newer. These tools handle personal data, so three things differ: a preview is always required, the Changes list is redacted, and each call touches exactly one customer. Agents never set or see passwords, never change an email address and never delete an account; those stay human, logged actions in admin. One setting applies: **Writable Customer Attributes** under *Agent Writes* lists the custom attribute codes an agent may set (empty by default).

Every customer tool answers with the common envelope plus `customer_id`, `email`, `firstname`, `lastname`, `group`, `website_id`, and where relevant `address_id`, `is_subscribed`, `welcome_email_sent` and `consent_source`.

### `create_customer`

| Argument | Notes |
|----------|-------|
| `email`, `firstname`, `lastname` | Required. An email already registered on the website is refused with the existing id. |
| `website_id`, `store_id` | Default: the connected store's website and store view. |
| `group` | Group name (`Wholesale`, …); default the store's default group. |
| `dob`, `gender`, `taxvat`, `middlename`, `prefix`, `suffix` | `dob` as `YYYY-MM-DD`; `gender` is `male`, `female` or `not_specified`. |
| `attributes` | `{ code: value }` for codes on the writable list. |
| `addresses` | Addresses to create with the account, each as in `save_customer_address`. |
| `send_welcome_email` | Default true: Magento sends its set-password email, so the customer chooses the password. `false` creates the account silently; the customer uses "forgot password" to get in. |

### `update_customer`

Identify the customer by `id`, or by `email` (plus `website_id` when it is not the connected store's). Then any of `firstname`, `lastname`, `middlename`, `prefix`, `suffix`, `group`, `dob`, `gender`, `taxvat`, `attributes`. Sending an `id` together with a different `email` is refused: emails do not change through Horizon. Note that store extensions may adjust what is saved (a VAT validator can move a customer to another group when a tax id changes); the result reports what Magento kept.

### `save_customer_address`

`customer_id` or `email`, optional `address_id` to update one, then `firstname` and `lastname` (default the customer's own on a new address), `company`, `street` (lines), `city`, `region` (name or code, required where the country has regions), `postcode`, `country_id` (ISO-2), `telephone`, `vat_id`, `default_billing`, `default_shipping`.

### `set_newsletter_subscription`

`customer_id` or `email`, `subscribed` (true or false) and `consent_source`: where and when the customer gave or withdrew consent, for example "phone call 2026-11-08, asked to be added". The call is refused without it (`CONSENT_REQUIRED`); the text is kept in the audit trail unredacted so the merchant can show the basis for the change.

## What is not written

Write tools never refund (credit memos stay a human action), never delete anything, never create configurable products or upload images yet, never set or change passwords or email addresses, and never change the store's configuration.
