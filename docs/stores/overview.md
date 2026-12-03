---
sidebar_position: 1
title: Stores overview
description: How stores are organised in the Horizon dashboard — one row per connected Magento, with usage and limits tracked per store.
---

# Stores overview

A **store** in Horizon is one connected Magento — one row per base URL. If your Magento install serves multiple websites or brands, connect each storefront base URL as its **own Horizon store**: separate API keys, separate usage tracking, clean isolation. (Per-store-view targeting within a single connection is not supported today.)

## What lives on a store record

The dashboard surfaces:

- **Name** — display only.
- **Base URL** — the public storefront URL. Must be reachable from the Horizon gateway.
- **API key** — visible only at create / rotate time.
- **Status** — active / inactive (kill switch).
- **Created at** — when the store was added.
- **Connection state** — result of the last **Test connection** run: reachable or not, the Magento version and the extension version the store reported.
- **Usage** — this store's share of the calls made this month (the quota itself is account-wide; see [Usage analytics](/docs/stores/usage-analytics)).

Internally, each row lives in the `stores` table of `byte8_horizon`, owned by your `user_id`. All MCP traffic and usage logs join through this row.

A store is visible to its owner only until the owner shares it with an organisation; see [Teams and email notifications](/docs/stores/teams) for roles and for who receives which email.

## Plan limits

Limits are tier-driven and applied to your account automatically from your subscription (they refresh on every dashboard sign-in and hourly in the background, so an upgrade takes effect within the hour even if you only use MCP):

| Tier | Max stores | MCP calls / month | Assistant messages / month |
|------|------------|-------------------|----------------------------|
| Starter | 1 | 10,000 | 500 |
| Pro | 3 | 100,000 | 3,000 |
| Agency | 15 | 500,000 | 15,000 |
| Enterprise | Unlimited | Unlimited | Unlimited |

The account owner is emailed when a monthly allowance is on course to run out, at 80 % used and when it is reached — once per threshold per month, for MCP calls and assistant messages alike. These warnings go to the owner even when the store is shared with a team.

MCP call quotas are soft caps (see [Usage analytics](/docs/stores/usage-analytics)). The assistant allowance is a hard cap on every plan: past it the widget tells shoppers the assistant is unavailable until the month rolls over. The Pro plan's 14-day free trial runs on Pro limits.

When you hit the limit, the dashboard surfaces the constraint and `createStore` returns a structured error. Upgrading or removing an unused store unblocks immediately.

## Active vs inactive

Toggle a store to **inactive** to pause MCP traffic for it without deleting the record. Useful for:

- Maintenance windows on the Magento side.
- Disputed billing on a specific store (pause without losing history).
- Testing what happens to your agent integration when a store goes offline.

Inactive stores still count toward your max-stores limit. Delete the record outright if you want the slot back.

## Deleting a store

Deleting removes the store, invalidates the API key, deletes its assistant settings and conversation transcripts, and detaches its usage history (retained for account-level totals, no longer attributable to the store). The Magento side is untouched — you should also disable the extension or rotate the key on Magento admin if you don't want stale `/horizon/*` traffic.

## Next

- [API keys](/docs/stores/api-keys) — rotation, leak response, multi-environment patterns.
- [Usage analytics](/docs/stores/usage-analytics) — daily / per-tool / per-store breakdowns.
