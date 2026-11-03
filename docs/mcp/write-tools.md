---
sidebar_position: 4
title: Write tools
description: Let an AI agent change your store through Horizon — a separate write key with scopes, a preview before every write, and a full list of changes.
keywords: [mcp write tools, agent writes, cms page, write key, dry run, audit trail, magento ai agent]
---

# Write tools

Every Horizon tool described so far reads. Write tools let an agent **change** the store: today a CMS page, next product attributes and order actions. They are built so that handing an agent write access is a decision you can make per scope, watch, and undo.

## How it is kept safe

**A second key.** The API key you paste into Magento only reads, even if it leaks. Writes need a separate **write key** (`hzw_…`) issued on the store's page in the dashboard under **Agent write access**. The write key also reads, so an agent needs only one bearer.

**Scopes on both sides.** When you issue the key you choose scopes: `cms:write` (CMS pages), `catalog:write` (products, prices, stock), `sales:write` (invoices, shipments). The gateway only lists write tools to a session whose key carries the scope. The Magento extension keeps its own copy, set under *Stores › Configuration › Byte8 › Horizon › Write Scopes*, and refuses any write outside it. Both must agree; the store page shows what Magento reports after a Test connection.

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

## What is not written

Write tools never touch orders' money (refunds stay a human action), never delete, and never change the store's configuration. Product and order writes arrive in later releases behind their own scopes; the Changes list and the preview step apply to them in the same way.
