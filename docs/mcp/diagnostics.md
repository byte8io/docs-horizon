---
sidebar_position: 5
title: Integration diagnostics
description: Let a support agent troubleshoot the integrations installed in your store — first the PlentyONE connector — through Horizon with a separate diagnostics key that reads redacted evidence and nothing else.
keywords: [integration diagnostics, diagnostics key, plentyone connector, mage2plenty, support assistant, mcp, magento ai agent, troubleshooting]
---

# Integration diagnostics

Keeping an ERP connector such as the PlentyONE connector healthy means reading logs, the database, profile configuration and the ERP's responses together. Horizon can hand that reading to an AI support agent: the Magento extension exposes **redacted diagnostics** of the installed integrations, and four MCP tools let an agent — Byte8 support, or your own Claude Desktop / Claude Code — answer questions like *"why did SKU X fail to export?"* with the evidence attached.

Nothing here writes. The agent sees what a support engineer would have asked you to paste into a ticket, with the personal data already removed.

## The diagnostics key

Your store has up to three keys for Horizon:

| Key | Prefix | Unlocks |
|-----|--------|---------|
| API key | `hz_` | Catalog, orders, customers, store info — the [read tools](/docs/mcp/tools). |
| Write key | `hzw_` | The read tools plus the [write tools](/docs/mcp/write-tools) in its scopes. |
| **Diagnostics key** | `hzd_` | **Only** `ping`, `list_stores` and the four `integration_*` tools below. |

The diagnostics key is deliberately a separate key rather than a scope: a support engineer must not need your orders and customers to diagnose a sync, and your read key must not open the diagnostics. The gateway lists and serves the `integration_*` tools only to a session authenticated with the diagnostics key, and refuses every other tool to that session. The Magento extension checks the key type again on its side: the diagnostics endpoints accept only the diagnostics key and answer `401` to the read or write key. A leaked read key cannot pull diagnostics even if the gateway were bypassed.

## Setting it up

1. Install an integration module that registers a diagnostics source. For the PlentyONE connector that is **`byte8/module-plenty-horizon`** (alongside `byte8/module-horizon`). Without such a module the store reports no sources and the tools return an empty list.
2. On the store's page in the dashboard, under **Support diagnostics**, click **Issue diagnostics key**. Copy the key; it is shown once.
3. In Magento admin, *Stores › Configuration › Byte8 › Horizon*: paste it into **Diagnostics Key**.
4. Back in the dashboard, run **Test connection**. The card confirms Magento has the key and lists the integrations that report diagnostics (for example *PlentyONE connector*).
5. Give the key to the support agent. Connect its MCP client to `https://horizon.byte8.io/mcp` with `Authorization: Bearer <diagnostics key>`, exactly as described in [Connecting Claude](/docs/mcp/connecting-claude); its tool list will show the four tools below and nothing else.

**Re-issue** replaces the key; the old one stops working immediately and must be pasted into Magento again. **Revoke** removes it: agents lose access at once, your read and write keys are unaffected.

## The redaction promise

The integration redacts its bundles **before they are stored** in your Magento database; neither the gateway nor the agent ever sees an unredacted bundle. Emails, names, addresses, phone numbers, tokens, passwords and API credentials are stripped; orders and customers appear as ids, status and timestamps. What remains is configuration, state, counters, error messages and the ERP's response bodies with the same treatment applied. The snapshot is built periodically by the integration (and after sync runs), so most questions are answered from a stored bundle in well under a second; the tools can ask for a rebuild when needed.

## The tools

All four need the diagnostics key. `source` is the integration type from `integration_sources` and may be omitted whenever the store exposes exactly one source.

### `integration_sources`

No arguments. Returns the integrations this store reports diagnostics for:

```json
{ "sources": [ { "type": "plenty", "label": "PlentyONE connector", "explain_kinds": ["sku", "order", "profile"] } ] }
```

`explain_kinds` are the entity kinds `integration_explain` accepts for that source. Call this first in a support session; an empty list means no installed integration reports diagnostics.

### `integration_snapshot`

The integration's snapshot bundle: connection health, cron and queue state, sync profiles and schedules with their last runs, recent errors and log lines, mappings and reference caches.

| Argument | Type | Notes |
|----------|------|-------|
| `source` | string (optional) | Integration type, e.g. `plenty`. |
| `sku` | string (optional) | Focus on one product. |
| `order` | string (optional) | Focus on one order (increment id or entity id). |
| `profile` | string (optional) | Focus on one sync profile (id or code). |
| `since` | string (optional) | Look-back window for logs and history, e.g. `24h`, `7d`. |
| `sections` | string[] (optional) | Only these sections of the bundle (names as they appear in a full bundle's `sections`, e.g. `cron`, `profiles`). Omit for all. |
| `refresh` | boolean (optional) | `true` rebuilds the bundle now — slow (seconds to a minute). Default `false` returns the stored bundle. |

**Returns** the bundle as the integration built it: `schema`, `generated_at`, `base_url`, `duration_ms`, `filters`, `sections{…}`, `errors`. Agents are told to keep calls small — pass `sections` and a focus filter rather than pulling everything — and to use `refresh` only when the stored bundle is older than the problem.

### `integration_explain`

Everything the integration knows about one entity.

| Argument | Type | Notes |
|----------|------|-------|
| `kind` | string | One of the source's `explain_kinds` — PlentyONE connector: `sku`, `order`, `profile`. |
| `id` | string | The SKU, the order increment id / entity id, or the profile id / code. |
| `source` | string (optional) | Integration type. |

**Returns** `kind`, `id`, `generated_at`, `snapshot_generated_at`, `evidence{…}` (mapping and sync state, recent attempts with the ERP's response bodies and log lines), `knowledge_terms[]` (what the integration extracted from the errors) and `knowledge[]` (matching sections of the support guide).

### `integration_knowledge`

Search the integration's support guide.

| Argument | Type | Notes |
|----------|------|-------|
| `query` | string | Symptom, error message or topic — in the words the merchant or the log uses (German or English for the PlentyONE connector), e.g. `Barcode muss ausgefüllt sein`. |
| `limit` | number (optional) | Maximum sections (default 5). |
| `source` | string (optional) | Integration type. |

**Returns** `query` and `results[]` with `id`, `title`, `doc_title`, `module`, `tags`, `score`, `body`.

## Example questions

- *"Why did SKU ABC-123 fail to export to PlentyONE?"* → `integration_explain { kind: "sku", id: "ABC-123" }`; the agent quotes the last attempt's response body and the matching guide section.
- *"Order 100004521 is not in PlentyONE."* → `integration_explain { kind: "order", id: "100004521" }`.
- *"Stock has not updated since yesterday."* → `integration_snapshot { sections: ["cron", "profiles"], since: "24h" }`, then `integration_explain { kind: "profile", id: "<stock profile>" }`.
- *"What does 'Barcode muss ausgefüllt sein' mean and how do I fix it?"* → `integration_knowledge { query: "Barcode muss ausgefüllt sein" }`.

Agents are instructed to show the evidence (log line, response body) next to every explanation and to phrase causes as *likely*, not certain. Fixing anything remains a human action in the Magento admin or on the command line; the diagnostics key never grants a write tool.

## Errors you may see

| Tool error | Meaning |
|------------|---------|
| `… need the store's diagnostics key …` | The session used the read or write key. Issue a diagnostics key under **Support diagnostics** and reconnect with it. |
| `… (DIAGNOSTICS_NOT_CONFIGURED)` | Magento has no diagnostics key yet — paste it under *Byte8 › Horizon › Diagnostics Key* and run Test connection. |
| `… (SOURCE_NOT_FOUND)` | No integration with that `source` type is installed; check `integration_sources`. |
| `… (BAD_REQUEST)` | An unknown `kind` for `integration_explain`; use one of the source's `explain_kinds`. |
