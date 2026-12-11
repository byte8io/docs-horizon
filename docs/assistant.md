---
sidebar_position: 5
title: AI Shopping Assistant
description: An on-site AI chat assistant for your storefront, answering product and order questions from your live catalog.
---

# AI Shopping Assistant

Horizon includes an **on-site shopping assistant**: a chat widget on your storefront that answers shopper questions — *"do you have this in stock?"*, *"where's my order?"* — grounded in your live catalog through the same read-only access the MCP gateway uses. Byte8 hosts the AI; you don't bring your own model or API keys.

The widget is a self-contained script tag injected through Magento's standard `before.body.end` container, so it works on any theme that renders that container — Luma, Hyvä and custom themes alike — with no template changes.

The widget's own copy — greeting, input placeholder, buttons and service notices — follows the store view's locale: English, German, French, Spanish, Italian and Dutch are built in, and any other locale falls back to English. The assistant's replies always follow the language the shopper writes in, whatever the store locale.

## Enable it (two switches)

1. **Horizon dashboard → Assistant**: pick the store, toggle **Enabled**, optionally set the assistant's name, accent colour, a **welcome message** (the first bubble the widget shows when opened, up to 400 characters, `{name}` becomes the assistant's name; empty = the built-in greeting in the store's language) and custom instructions (tone, policies; up to 12,000 characters). This generates the store's *publishable key* — you don't need to copy it anywhere.
2. **Magento admin → Stores → Configuration → Byte8 → Horizon → AI Shopping Assistant → Enabled = Yes** (requires **Gateway URL** and **API key** set under General). The extension fetches the widget configuration from the gateway automatically and injects the widget on every storefront page.

### Age gates and consent walls

If your storefront shows an age-verification or consent gate first, you can hold the chat widget back until the visitor has passed it — no theme changes needed (extension 1.7+). Under **AI Shopping Assistant** set **Load After Cookie** to the cookie your gate sets (for example `age-confirmation`), optionally **Required Cookie Value** (`true`) when any value should not count, and **Gate Passed Event** if your gate dispatches a `window` event when the visitor passes (for example `ageVerificationCompleted`). Until the cookie exists the page carries only a tiny loader that re-checks every 1.5 seconds; the event makes the widget appear instantly. Leave the fields empty to show the widget on every page.

### Where the button sits

The chat button is a labelled pill — "Ask Carlo", "Frag Carlo", in the store view's language — in the bottom-right corner, 24 px from the edges, and the chat panel opens above it. If it overlaps your theme's own back-to-top or cookie button, move it under **AI Shopping Assistant → Widget Position** (bottom right or bottom left), **Bottom Offset** and **Side Offset** (px, up to 400; extension 1.8+).

Config is cached for 1 hour on the Magento side — run `bin/magento cache:flush` to pick up dashboard changes immediately. Browsers cache the widget script itself for 5 minutes, so a change to the widget's look (including after a Horizon release) reaches shoppers within a few minutes; to see it at once, hard-reload the page.

## The chat window

Shoppers get a few controls of their own, in the store view's language. None of them needs an extension update: the widget is served by Horizon.

- **Suggested questions.** Under the greeting the widget offers buttons a shopper can press instead of typing. By default these are three built-in questions (order status, delivery time, returns) in the shopper's language. Under **Dashboard → Assistant → Suggested questions** you can write up to four of your own (80 characters each) or switch them off. Your own questions are shown as you wrote them, in one language.
- **Thumbs up / down.** Each finished reply can be rated. You see the ratings in **Conversations**: a "Helpful" or "Not helpful" marker on the conversation and on the reply itself.
- **Contact page.** Enter the address of your contact page under **Dashboard → Assistant → Contact page**. The assistant gives it to shoppers when it cannot help or they ask for a person, and the widget shows a "Contact us" link after a thumbs-down. Nothing the shopper typed is sent to that page.
- **Knows the page.** On a product page a shopper can ask "is this in stock in blue?" without naming the product. The widget sends the page's address (without its query string), its title and the product SKU with each message. Horizon uses them for that reply and does not store them.
- **Stop.** While a reply is being written, the Send button becomes Stop. The text written so far stays. The reply still counts towards your allowance, and the full text appears in the transcript.
- **New conversation.** The **+** button in the header starts again from the greeting. The earlier conversation stays in your dashboard.
- **Size.** A header button steps the window through three sizes: 360 × 520, 400 × 800, and 600 wide at the full height of the browser window. The middle size is remembered on the next page; the widest is not, so it never covers a product page the shopper has just opened. On a phone the widest size fills the screen.
- **Long answers.** While a reply is written the window stops scrolling once the reply's first line reaches the top, so the shopper reads from the start.
- **Copy and download.** Two header buttons copy the conversation or save it as a text file.

## Your FAQ

**Dashboard → Store → FAQ** holds the answers your team writes for the questions shoppers ask most. The assistant searches these first (`search_faq`, called alongside the store information) and quotes the best match in your wording, so write each entry as a plain fact in your store's voice — one question, one answer — and add **keywords** for the other ways shoppers phrase it, including the other language. Entries can be switched off without deleting them; a store holds up to 500.

Why a FAQ rather than a page: Knowledge Pages are sent whole on every policy question, which suits four policy pages and not eighty answers. FAQ entries are searched, so only the matching ones reach the model, however many you keep. Facts the assistant reads live — stock, prices, delivery costs, the free-delivery threshold, minimum order — do not belong in the FAQ; they would go stale and contradict the live tools.

The quickest way to fill it is from [Knowledge gaps](/docs/knowledge-gaps): every open topic has an **Answer in FAQ** button that opens a pre-filled entry, and saving it marks the gap resolved.

## Current notice

For temporary situations, such as slower dispatch before a holiday or a carrier strike, set a notice under **Dashboard → Assistant → Current notice**. Unlike an FAQ answer, the assistant always has the notice to hand, so it does not depend on a search finding it.

- **Notice**: your own wording, up to 800 characters. The assistant gives it in the shopper's language.
- **Applies to**: delivery and order questions (the assistant gives the status of the shopper's own order first, then the notice), or every conversation.
- **Last day**: the notice stops by itself after this date. Leave it empty to keep it until you remove it. The date is counted in UTC.
- **Don't give arrival dates**: while the notice is active, orders that have not been sent get no arrival date, only the notice and the promise of a dispatch confirmation with tracking. Orders already sent keep their tracking details.
- **Late orders**: normally the assistant apologises for a late order and gives your contact details straight away. With this switch on, it gives the notice as the likely reason and offers your contact details for urgent cases only.

A notice does not change your delivery figures. If your dispatch time has really changed, also raise the handling time in Magento under **Stores → Configuration → Byte8 → Horizon → Delivery Estimates**.

## What it can do

- Search products, quote prices and stock from live tool calls — it only states catalog facts returned by your store, and says so when it can't find something. It can recommend best sellers and top-rated products, confirm colours and sizes on configurable products, and quote reviews.
- Delivery questions — ships-to countries, live carrier rates and estimated arrival dates for a postcode, free-shipping thresholds — from the same shipping engine your checkout uses, with the dates computed by the Magento module from your [Delivery Estimates](/docs/magento-extension/configuration#delivery-estimates) settings.
- Store questions — contact details, opening hours, payment methods, whether prices include tax, and your returns / delivery / payment policies, answered from your FAQ entries first and otherwise quoted from the CMS pages you select as **Knowledge Pages** in Magento admin, plus the free-delivery threshold and minimum order value read from your shipping configuration (extension 1.5+). A Knowledge Page can be a **disabled** CMS page (extension 1.7+) — handy for an FAQ written for the assistant only: it is read, never linked, and not visible on the storefront. Write such a page as plain facts in the store's own voice (one question, one answer), not as example dialogues — pages are data the assistant quotes, while tone and behaviour belong in the custom instructions.
- Order status lookup — **only** when the shopper provides both their order number *and* the email used at checkout, matched server-side. The response is limited to status, items, totals, payment status, invoices and credit memos, shipments with tracking numbers and the delivery estimate; names, email addresses and postal addresses are never passed to the model.
- Follow your **custom instructions** for tone and store policies.
- Notice when the site is broken. When a shopper says the checkout hangs, a payment fails or a login is refused, the assistant answers them as usual and records a report. It also notes when the shopper says the suggested fixes did not help. Several shoppers with the same kind of problem become a [site issue](/docs/site-issues) and you are told by email, Pulsar alert or webhook.

- **Guides and articles.** For how-to and "which should I choose" questions it searches your CMS pages and blog posts (Magefan Blog is supported out of the box, module 1.4+), reads the best match and answers from it with a link to the article. It never claims you have no blog without searching.

## Add to basket

With extension **1.11 or later**, the assistant can show an **Add to basket** button under a product the shopper wants. It is on by default and has its own switch: **Stores → Configuration → Byte8 → Horizon → AI Shopping Assistant → Add to Basket in Chat**.

- **The shopper adds, not the assistant.** The assistant only offers the button. The product goes into the basket when the shopper presses it, in their own session, through your store's normal add-to-basket: stock, minimum and maximum quantities, price rules and tracking all apply. The assistant is told never to say it added something.
- **Products with options.** For sizes and colours the assistant asks which one the shopper wants first. Bundles, grouped products and products with required custom options are not offered; the assistant links to the product page instead.
- **What you see.** **Assistant → Sales from the chat and agents** shows, for the last 30 days, how often the button was pressed, the orders placed from those baskets, the value of the added products and the order totals, with a link to the conversation while it is still kept. Figures arrive within about five minutes (the extension reports them from Magento cron).
- **What is sent to Horizon.** The product and quantity added, and for an order its number, total and the added lines. No name, address, email address or payment data.

Checkout stays in your store: the assistant cannot place orders, apply discounts or take payment.

AI agents that connect over MCP (ChatGPT, Claude and others) have their own way to hand a basket to a shopper: the [`create_cart_link`](/docs/mcp/tools#create_cart_link) tool. Its orders appear in the same card, marked "Agent link".

## What it deliberately can't do

- No checkout, payment, discounts, refunds, or order changes. It cannot put anything in a basket by itself; with [Add to basket](#add-to-basket) it can only offer a button the shopper presses.
- No access to customer accounts or order lists — the two-field order lookup is the only order surface.
- Off-topic questions are politely declined.

## Privacy & security

- The widget embeds a **publishable key** (`hzp_…`) that only grants assistant chat for your store — it cannot call MCP tools or the admin API. Rotate it any time from the dashboard.
- Conversations are scoped to the shopper's own browser session.
- Wrong order-number/email combinations return a neutral "not found" — order numbers can't be probed.
- Configuration problems on your side (a carrier that fails, a cart rule that makes shipping free below the threshold) are never described to shoppers as bugs; the assistant answers with what it can confirm and points to your contact channels for the rest.

## Bot protection

A chat box on a public page gets found by scripts, and every reply they draw counts against your allowance. **Dashboard → Assistant → Protection** has five controls. Shoppers should never notice the first four.

| Control | What it does | Default |
|---|---|---|
| **Limit messages per visitor** | 30 messages an hour and 80 a day, 4 new conversations an hour and 10 a day, per visitor. Far above what a shopper sends. | On |
| **Browser check** | Confirms the message comes from a real browser, with Cloudflare Turnstile. Invisible for nearly everyone; a few visitors are asked to tick a box. *Only when a visitor would be refused* runs it in place of a refusal; *Every visitor* runs it once before the first message. | Off |
| **Automated traffic** | Looks for signs of a script: the same opening line from many sessions, many sessions from one visitor, text that was never typed. *Mark* labels the conversation "Likely automated" and still answers; *Don't answer* refuses it (with the browser check on, the visitor is checked first and answered if they pass). | Mark |
| **Email on an unusually busy day** | One email when a day reaches twice your store's usual number of replies (the median of its active days in the last two weeks, and never below 40). It goes to the store's owner and to everyone on the store's team who has store alerts switched on (see [Teams and email notifications](/docs/stores/teams)). | On |
| **Daily reply cap** | Optional ceiling. Once the assistant has sent that many replies in a day (UTC) it pauses until the next day and the same people are emailed. | None |

Without the browser check, a "visitor" is a network address, so people behind one office or mobile network share an allowance. A visitor who passes the check gets an allowance of their own, which is the main reason to switch it on.

A refused shopper sees a short notice in their own language that the message limit is reached for now and to contact the shop directly. The card also shows the last seven days: how many visitors were refused, checked, or marked as automated, so you can tell whether a setting is catching scripts or people.

### Browser check and your privacy policy

The browser check is [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/). It loads only for visitors who are checked: nobody with the setting *Off*, only visitors at a limit with *Only when a visitor would be refused*, every visitor who opens the chat with *Every visitor*. It sets no cookies. It is still a third-party service that receives the visitor's IP address and browser details, so before you switch it on:

- name Cloudflare Turnstile in your privacy policy as a processor used to protect the chat from automated abuse (legitimate interest, Art. 6(1)(f) GDPR, is the usual basis; ask your own adviser);
- link Cloudflare's [privacy policy](https://www.cloudflare.com/privacypolicy/) and [Turnstile privacy addendum](https://www.cloudflare.com/turnstile-privacy-policy/).

The check runs in a frame served from `horizon.byte8.io`, so your storefront never loads Cloudflare scripts itself. Extension 1.10 or later allows that frame in the storefront's Content Security Policy; on an older extension, pages with an enforced policy (the checkout) block it and the check cannot complete there.

To tell visitors apart Horizon stores a keyed hash of the network address with each conversation. The key changes every day, so the hash separates visitors within one day and cannot be turned back into an address or followed across days. The address itself is never stored.

## Data retention

Conversations are not kept forever. **Dashboard → Assistant → Data retention** sets how long: 30, 60, 90 or 180 days, or one year. The default is 90 days.

Once a message is older than that, Horizon deletes it for good: the shopper's text, the assistant's reply and anything the assistant looked up to answer, such as an order status. A conversation whose last message is that old is deleted whole, with its session id and visitor hash. Bot-protection records of the same age go too. The delete runs every hour, and shortening the period removes what is now too old at the next run.

What is kept is a count: one row per reply with the store, the time and nothing about the shopper or what was said. Your usage figures and invoices are built from it.

Two things follow from the period you choose:

- **Conversations**, **Knowledge gaps** and the token figures on the usage pages only reach back as far as the conversations do.
- State the same period in your privacy policy, where you describe the chat.

Our nightly database backups are kept for 30 days, so a deleted conversation leaves the last backup up to 30 days after it leaves the live system.

## Data processing agreement

If your shop serves customers in the EU or the UK, data protection law (Art. 28 GDPR) requires a written agreement between your company and Byte8, because the assistant processes your shoppers' messages on your behalf. In German this is the *Auftragsverarbeitungsvertrag* (AVV).

The store's owner accepts it once under **Account → Data processing** at [app.byte8.io/account/data-processing](https://app.byte8.io/account/data-processing). It is offered in English and German; the language you accept is the binding one. Afterwards the page shows who accepted which version and when, and prints the agreement with that record. A confirmation is emailed to the account address. Team members invited to a store do not accept it.

The companies Byte8 uses to run the assistant are listed at [byte8.io/legal/subprocessors](https://byte8.io/legal/subprocessors). Before one is added or replaced, every account owner is emailed at least 30 days in advance and can object within 14 days.

## Transcripts & usage

**Dashboard → Assistant → Conversations** lists every conversation still within the store's [retention period](#data-retention) with the full transcript, which tools the assistant called, the model used and token usage. Assistant messages are metered separately from MCP API calls, against your plan's monthly allowance (Starter 500, Pro 3,000, Agency 15,000, Enterprise unlimited). The allowance is a hard cap: once reached, the widget answers shoppers with a short "unavailable this month" message until the month rolls over or you upgrade. The dashboard overview shows how much of it you have used.

You are emailed as the allowance runs down, once per threshold per month: when the month-end projection from your current pace overshoots the allowance (from the 5th of the month, once a quarter is used), at 80 % used, and when it is reached. The same applies to MCP tool calls. Each email shows the figures, the reset date and the next plan up.

## GraphQL

Settings and transcripts are scriptable via the [admin API](/docs/api/graphql): `assistantSettings` (including the protection settings), `assistantProtection` (what was refused or checked lately), `conversations` (cursor-paginated), `conversation`, `updateAssistantSettings`, and `rotateAssistantKey` (returns the publishable key — shown once).
