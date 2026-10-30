---
sidebar_position: 6
title: AI Readiness
description: See whether AI crawlers can read your store, what answer engines can parse from your product pages, and which AI assistants actually send you crawlers and shoppers.
keywords: [ai readiness, aeo, answer engine optimization, gptbot, claudebot, perplexitybot, robots.txt, structured data, json-ld, product schema, ai referrals]
---

# AI Readiness

Answer engines (ChatGPT search, Perplexity, Google AI Overviews, Copilot, Claude) find products the way search engines do: they crawl the store, read the structured data on product pages, and pull product feeds. Horizon's **AI readiness** page, under each store, shows where you stand on the parts you can control and measure:

1. **Crawler access** — can each AI crawler read the store?
2. **Structured data** — what can answer engines parse from your pages?
3. **AI visibility** — which crawlers actually came, what they read, and which shoppers arrived from an AI assistant.

Open it from a store's page with the **AI readiness** button.

## Crawler access

The gateway fetches your home page, a best-selling product and a top category as each AI crawler (OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Googlebot, Bingbot, GPTBot, ClaudeBot and others), reads your `robots.txt`, and reports a verdict per crawler:

| Verdict | What it means | Where to fix it |
|---|---|---|
| Allowed | Page served | — |
| Blocked by robots.txt | A `Disallow` rule covers the page for that token; the report names the group and line | *Content › Design › Configuration › Search Engine Robots*, or your SEO module's per-store rules |
| Blocked by WAF / UA rule | The crawler gets 403/405/406 while a browser gets the page | Hosting firewall, Cloudflare WAF, bad-bot lists |
| Blocked by region rule | HTTP 451, or the probe itself is refused by a geo rule. AI crawlers run from datacenters outside your market and are refused the same way | Exempt the published crawler IP ranges, or accept that AI assistants will not see the store |
| Behind HTTP auth | HTTP 401 (a staging site) | Nothing, unless this is the live store |
| Challenged | A bot-management interstitial instead of the page | Cloudflare *Block AI bots* / Bot Fight Mode: allow verified AI crawlers |
| Rate limited | HTTP 429 | Raise the limit for verified crawlers |

Crawlers are grouped by what they do: **answer engines** fetch pages live to answer a shopper; **search** crawlers feed an index that also powers AI answers; **training** crawlers collect pages for model training only. Keep the first two allowed; the third is your call.

The check runs daily. **Run crawler check** runs it now (once every ten minutes per store). The probe runs from the Byte8 gateway in the UK, so a rule that blocks only other regions is not visible from it.

## Structured data

Horizon does not generate markup; it audits what is there, whoever generates it. The gateway fetches a sample of pages (home, up to five products across product types, three categories) and checks their JSON-LD and microdata against what answer engines consume:

- **Product**: `name`, `image`, `description`, `sku`, `brand`, `gtin`/`mpn`, `url`
- **Offer**: `price`, `priceCurrency`, `availability`, `itemCondition`, `url`, `shippingDetails`, `hasMerchantReturnPolicy`
- `aggregateRating` when the product has approved reviews; `ProductGroup`/`hasVariant` or `AggregateOffer` for configurable, bundle and grouped products
- Exactly one `Product` node per page (a theme and an extension both emitting one can suppress rich results); `BreadcrumbList`; `Organization` with `sameAs` and `WebSite` with `SearchAction` on the home page
- Availability in the markup compared with the catalogue

Findings are rolled up across pages. **Errors** cost shopping and rich-result eligibility; **warnings** are signals assistants use to rank and describe products.

The page also tells you what generated the markup and the fix path: **Byte8 SEO Suite** (its structured data covers the full checklist), **Hyvä** (ships its own product JSON-LD), **Luma microdata only** (answer engines parse JSON-LD first; install a Product JSON-LD module such as SEO Suite), or **none**.

**Audit markup** runs the audit now; it also runs daily.

## AI visibility

Horizon 1.5 installs the free, MIT-licensed `byte8/module-ai-visibility` module with the extension. It records, on your own server and nowhere else:

- **Crawler visits** per day, crawler and page type, from the web server access log (every request, cached or not), from Cloudflare analytics, or from a PHP counter that only sees requests missing the full-page cache. The card says which source produced the numbers.
- **AI referral sessions**: shoppers arriving from ChatGPT, Perplexity, Copilot, Claude, Gemini and others, and the orders placed in those sessions.

Configure the data source under *Stores › Configuration › Byte8 › AI Visibility* in Magento. With Varnish or the built-in full-page cache, point the module at the access log; the PHP fallback undercounts.

The same numbers appear in the module's own admin report under *Marketing › SEO & Search › AI Visibility*.

## Requirements

- Horizon extension **1.5 or newer** for the robots source, module facts and the visibility report. Older extensions still get the crawler check and the structured-data audit.
- A green **Test connection** on the store, so the gateway can ask the extension for sample products and categories. Without it only the home page is checked.
