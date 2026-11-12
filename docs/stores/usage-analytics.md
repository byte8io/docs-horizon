---
sidebar_position: 3
title: Usage analytics
description: Your quotas for the current billing period, usage and assistant tokens per period, daily volume, tool mix and per-store breakdown.
---

# Usage analytics

The dashboard's **Usage** page answers three questions: how much of this period's allowance is left, what each billing period consumed (calls, replies, tokens), and where the MCP calls are going (daily volume, tool mix, per store).

## Billing periods, not calendar months

Plans are sold per month and billed on the day you subscribed, so every quota counts from that day to the next renewal — a subscription started on the 20th runs 20th to 20th. Yearly plans get the same monthly windows on their anniversary day. Accounts without a subscription (trials, manual grants) use calendar months in UTC. The **This billing period** card at the top shows the window, the days left, and both quotas:

- **MCP tool calls** — used, allowance, percentage and calls left. A soft cap on paid plans.
- **Assistant replies** — same, for the [AI Shopping Assistant](/docs/assistant). A hard cap: when it is reached the widget is paused for shoppers until the period resets.

Usage warnings by email (on pace to run out, 80 % used, allowance reached) follow the same window, and the reset date in those emails is your renewal date.

## By billing period

A table of the last six periods, each with MCP calls, conversations, assistant replies and the assistant's tokens: **input** (fresh prompt text the model read), **cached** (prompt text re-read from the prompt cache — the store context and your instructions after the first reply of a conversation; a high share means fast, cheap replies), **output** (the replies themselves) and tokens per reply. Agency accounts see one row per store under each period.

Tokens are shown for information. Your plan is priced per reply, not per token; the figures explain the allowance and show what a long instruction block or a lot of Knowledge Page text costs in context. Tokens are only recorded for the assistant — an MCP client's own model usage is between you and that client.

## Assistant tokens per day

A stacked bar per day — input, cached input, cache writes, output — over the selected 7, 30 or 90 days. A jump in input without a jump in replies usually means the instructions or Knowledge Pages grew; a jump in output means longer answers.

## MCP tool calls

Every MCP tool invocation lands in `usage_logs`. The lower half of the page renders that data three ways so you can plan capacity, spot anomalies, and pick the right pricing tier.

## What's tracked

For every call:

| Field | Use |
|-------|-----|
| `store_id` | Which connected store the call targeted. |
| `tool_name` | Which MCP tool was invoked. Assistant exchanges are logged as `assistant.message` and metered against the separate assistant quota. |
| `execution_time_ms` | End-to-end gateway latency for that call. |
| `success` | Did the tool return successfully? |
| `created_at` | Timestamp, used for the daily and time-series views. |

Note: the **arguments** to the call are not stored. We log *that* `search_products` was called, not the query string. This is by design — your customers' search history shouldn't be queryable from Horizon, and our DB isn't a target for catalog data exfiltration.

## The three views

### Daily volume

An area chart over the last N days (selectable: 7, 30, 90). Shows total calls per day, plus a stacked breakdown by `success` so you can see error bursts.

Analytics retention per plan (the history we commit to keeping):

| Tier | Retention |
|------|-----------|
| Starter | 30 days |
| Pro | 90 days |
| Agency | 180 days |
| Enterprise | Custom |

### Tool mix

A bar chart showing call counts per tool. Typical healthy mix for a B2C store:

- `search_products`: 50-60%
- `get_product`: 25-30%
- `get_inventory`: 10%
- everything else: the long tail

If `ping` is suddenly your top tool, something's wrong with an agent client's keepalive — investigate.

### Per-store

A pie chart breaking down call volume across your connected stores. Useful for Agency tier customers running many merchants.

## Quota & overage

Your **account's** current period sits against the plan's monthly cap (the quota is account-wide across all your stores; the per-store view shows where the calls came from). The dashboard shows used, allowance, percentage and calls left.

When usage approaches the quota, the dashboard surfaces a warning. Past 100%, calls continue and the excess is tracked.

Overage pricing is $5 per 1,000 calls (see [pricing](https://byte8.io/products/horizon#pricing)). **Automated overage billing is coming soon** — until it ships, overage is settled per your plan terms rather than charged automatically.

## Reading the data programmatically

Five GraphQL queries surface the same data:

- `rateLimitStatus` — current period usage vs quota, with `periodStart`, `periodEnd` and `daysLeft`.
- `usagePeriods(months: Int)` — per billing period (newest first, up to 12): MCP calls, conversations, replies, input / cached / cache-write / output tokens, per store.
- `assistantTokensDaily(days: Int, storeId: ID)` — assistant tokens and replies per day.
- `usageAnalytics(days: Int)` — aggregate across all stores. Returns daily, per-tool, per-store rollups.
- `storeUsageAnalytics(storeId: ID!, days: Int)` — same shape but scoped to one store.

See [GraphQL API](/docs/api/graphql) for the full type definitions.

## Capacity planning

A rough rule of thumb for picking a tier (account-wide):

- **< 300 calls / day** → Starter (10k / month).
- **300 – 3,000 calls / day** → Pro (100k / month).
- **3,000 – 15,000 calls / day** → Agency (500k / month, often for one or two heavy stores).
- **> 15,000 calls / day**, dedicated isolation, or compliance requirements → Enterprise.

If you're consistently in the overage band, upgrading is cheaper than the marginal $5/1k.

## Anomaly detection

We don't ship automated anomaly alerts yet — they're on the [roadmap](https://byte8.io/products/horizon) under "Webhook notifications for catalog changes" and an upcoming "Unusual usage" alert. For now, eyeball the daily chart weekly; sudden 10× spikes correlate strongly with either a key leak or an agent client misconfiguration (infinite retry loop on a transient error).
