---
sidebar_position: 2
title: Configuration
description: Every Horizon admin config field and what it does.
---

# Configuration reference

Configuration lives at **Stores → Configuration → Byte8 → Horizon** in Magento admin.

## General

| Field | Purpose |
|-------|---------|
| **Enabled** | Master kill switch. `No` returns `503` from `/horizon/api/v1/*` so the gateway treats the store as offline. |
| **API key** | The per-store secret issued by the Horizon dashboard. Paste the value shown once on store creation (or after a [rotation](/docs/stores/api-keys#rotating-a-key)). Stored encrypted in `core_config_data`. |
| **Gateway URL** | The Horizon gateway base URL (`https://horizon.byte8.io`). Used for outbound calls: catalog invalidation webhooks and the [AI Shopping Assistant](/docs/assistant) bootstrap. Leave empty to disable outbound calls. |

The dashboard generates the API key; the admin field just stores it. Anyone who can read `core_config_data` (with the crypt key) can recover it, so treat it as you would any other Magento secret — restrict admin access, rotate after staff turnover.

## AI Shopping Assistant

| Field | Purpose |
|-------|---------|
| **Enabled** | Injects the Horizon assistant chat widget on storefront pages. Widget configuration (publishable key, name, colour) is fetched automatically from the gateway using your API key — enable the assistant for the store in your Horizon dashboard first. See [AI Shopping Assistant](/docs/assistant). |
| **Write Key** | Optional (1.5+). The agent write key issued under *Agent write access* on the store's page in the dashboard. Only this key can call the `/horizon/api/v1/admin/*` write endpoints; the API Key above stays read-only. Empty = read-only store. |
| **Write Scopes** | Which writes the write key may perform: `cms:write` (CMS pages), `catalog:write`, `sales:write`. Enforced by the extension on every write; see [Write tools](/docs/mcp/write-tools). |
| **Knowledge Pages** | CMS pages the assistant (and the `get_store_info` tool) may quote when shoppers ask about delivery times, returns, refunds, payment or how to contact you. Leave empty to auto-detect pages whose title or URL key mentions shipping, delivery, returns, FAQ, customer service, contact, terms or payment — in English, German (Lieferung, Versand, Zahlung, Widerruf, AGB, Kontakt, Impressum…), French, Spanish, Italian or Dutch (1.5+). Page content is served as plain text. A selected page may be **disabled** in Magento (1.7+): it then becomes assistant-only knowledge — the assistant reads it and answers from it but never links it, and shoppers cannot open it. Auto-detection only considers active pages. Selecting pages replaces auto-detection, so pick every page the assistant should know. Budget: 12,000 characters per selected page (6,000 per auto-detected page; 1.8+), 24,000 in total — put long FAQ content in the dashboard [FAQ](/docs/assistant#your-faq) instead, which is searched rather than sent whole. |
| **Load After Cookie / Required Cookie Value / Gate Passed Event** | Hold the widget back until a cookie exists, for age-verification or consent gates (1.7+). See [Age gates and consent walls](/docs/assistant#age-gates-and-consent-walls). |
| **Widget Position / Bottom Offset / Side Offset** | Corner the chat button sits in (bottom right or bottom left) and its distance in px from the page edges (default 24, max 400; 1.8+). Raise the bottom offset when it overlaps your theme's back-to-top or cookie button. |

## Delivery Estimates

These settings let the assistant and the `get_order` / `estimate_shipping` tools say roughly when an order will arrive. The module computes the dates in the store timezone; the AI only reads them, or only the day counts if that is what you choose to show.

| Field | Purpose |
|-------|---------|
| **Handling Time (days)** | Days between an order being placed and being dispatched (default 1). Used for orders that haven't shipped yet and for quotes to new shoppers. |
| **Handling Time, Up To (days)** | Optional long end when dispatch takes a range (1.10+): 2 above and 3 here means "2 to 3 days". The earliest arrival counts from the short end, the latest from the long end. Leave empty for a fixed handling time. |
| **Tell Shoppers, Slow Items** | For orders and quotes holding a product with its own, longer handling time (see below; 1.10+). `Number of days only` (default): the assistant never names an arrival date for those orders, before or after dispatch, while other orders still get dates. `Arrival dates`: they are treated like any other order. Shown when **Tell Shoppers** is `Arrival dates`. |
| **Delivery Days** | Which days count when adding handling and transit days: `Monday to Friday` (default), `Monday to Saturday` for carriers that deliver on Saturdays (so a Thursday dispatch with 1–2 days lands on Friday or Saturday, not Monday), or `Every day`. Replaces the earlier yes/no "Count Business Days Only" switch; a stored `Yes` means Monday to Friday. (1.9+) |
| **Tell Shoppers** | `Arrival dates` (default): the assistant quotes the computed range, "between 16 and 17 November". `Number of days only`: the dates stay in Magento and the assistant quotes the day counts, "1 to 2 business days after dispatch", and will not name a day even when asked. Late orders are still detected either way. (1.9+) |
| **Transit Times** | Min/max days in transit per carrier, optionally per method code (e.g. `express`). Enter the carrier's own transit time here, not your dispatch time — that is Handling Time. When a carrier has no row, the module falls back to a time written in the method title, such as "Standard Delivery (3-5 days)"; otherwise it gives no estimate. |

### Products with their own handling time

Some products leave later than the rest of the catalogue: made to order, sent by a supplier, assembled on request. From 1.10 every product has two attributes in the **Delivery Estimates** group of the product form:

| Attribute | Code | Purpose |
|-----------|------|---------|
| **Handling Time, From (days)** | `byte8_handling_days_min` | Days until this product is dispatched. Empty = the store's handling time. |
| **Handling Time, Up To (days)** | `byte8_handling_days_max` | Long end of the range, e.g. 3 and 5 for "3 to 5 days". Empty = a fixed number of days. |

Set them on one product, or on many at once with **Catalog → Products → Actions → Update attributes**. A value on a configurable product covers all its variants unless a variant has its own.

An order waits for its slowest item, so one such product sets the handling time of the whole order, mixed baskets included. The order's `delivery_estimate` then carries the longer range in `handling_min_days` / `handling_max_days`, `extended_handling: true` and the SKUs responsible in `extended_handling_skus`, and the assistant tells the shopper the order ships once that item is ready. With **Tell Shoppers, Slow Items** on `Number of days only`, `estimate_format` is `days` for that order and no arrival date is sent. `estimate_shipping` answers the same way for a single product, so a shopper asking before buying hears the same time.

## CLI

The scalar fields can be set via `bin/magento config:set` (Knowledge Pages and Transit Times are easier to manage in admin):

```bash
bin/magento config:set byte8_horizon/general/enabled 1
bin/magento config:set byte8_horizon/general/api_key 'paste-key-here'
bin/magento config:set byte8_horizon/general/gateway_url 'https://horizon.byte8.io'
bin/magento config:set byte8_horizon/assistant/enabled 1
bin/magento config:set byte8_horizon/assistant/position bottom-right   # or bottom-left
bin/magento config:set byte8_horizon/assistant/offset_bottom 24
bin/magento config:set byte8_horizon/assistant/offset_side 24
bin/magento config:set byte8_horizon/delivery/handling_days 1
bin/magento config:set byte8_horizon/delivery/handling_days_max 3   # optional: "1 to 3 days"
bin/magento config:set byte8_horizon/delivery/slow_item_format days  # or dates
bin/magento config:set byte8_horizon/delivery/business_days 1
bin/magento cache:flush config
```

## Verifying the configuration

After saving config:

```bash
bin/magento cache:flush config
curl -i -H "X-Horizon-Key: <your-key>" https://your-store.example/horizon/api/v1/health
```

Expect `200 OK` with a JSON body containing `version` (extension) and `magento_version`. Other responses:

- `503` with code `DISABLED` — the Enabled toggle is off.
- `503` with code `NOT_CONFIGURED` — no API key saved yet.
- `401` with code `UNAUTHORIZED` — key mismatch (or the config cache wasn't flushed — try `cache:clean` as well).

## Next

- [Index freshness](/docs/magento-extension/indexer) — what triggers an index update and when AI sees stale data.
