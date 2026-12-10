---
sidebar_position: 6
title: Site Issues
description: Hear about a broken checkout, login or payment step from the shoppers who told your assistant, and send those issues to your own monitoring tool with a signed webhook.
keywords: [site issues, checkout broken, shopper reports, webhook, monitoring, incident, pulsar]
---

# Site Issues

Shoppers who cannot get through your checkout often tell the assistant before they tell anyone else. Horizon records those reports, groups them, and tells you when several shoppers hit the same kind of problem.

Open the page from a store with the **Site issues** button.

## What counts as a report

The assistant records a report when a shopper says a function of the site fails for them: the checkout or a page hangs, a button is missing or does nothing, a payment fails on the site, a login is refused, a password-reset or confirmation email never arrives, the age check rejects them, a delivery option cannot be selected, a return cannot be started.

It does not record questions about how something works, late deliveries, products that are out of stock, or complaints about prices and policies.

Each report has a category, a one-sentence summary written by the assistant in English, and the shopper's own words, shortened and with names, email addresses, phone numbers, order numbers and document numbers removed.

| Category | Examples |
|---|---|
| Checkout | Spinner never ends, cannot get from cart to checkout |
| Payment | Payment refused or failing on the site |
| Login | Correct password refused |
| Password reset | Reset or confirmation email never arrives |
| Age check | The check rejects the shopper's document |
| Delivery options | A carrier or pickup point cannot be selected |
| Returns | The return form cannot be completed |
| Other | Anything else that does not work |

## When a report becomes a site issue

- **It opens** when enough shoppers report the same category within 6 hours. Unless you change it, that is 3 different shoppers, or 2 when the suggested fixes did not help one of them (see below). One shopper never opens an issue: a single person may have a browser extension that breaks the page, or a card that is declined.
- **It grows** as more shoppers report the same category.
- **It closes** after 12 hours without a new report, or when you press **Mark resolved**. Reports from before that moment never reopen it; new reports can open a new issue.

Two things are left out on purpose. Conversations marked as likely automated do not count, and reports that all arrive within one minute open nothing. Age check reports are listed but never open an issue, because most of them are documents the check does not accept, not a fault.

Reports that have not become an issue are listed under **Single reports**, so a low-traffic store still sees them.

### Reports that weigh more

When a shopper reports a problem, the assistant suggests what to try: reload the page, another browser or device, clearing cookies. If the shopper answers that it still does not work, or says from the start that they already tried another browser or device, the report is marked **Tried the fixes, still failing**. A problem that survives those steps is unlikely to be the shopper's own device, so that shopper counts twice.

Reports are added up in points: 1 for a shopper, 2 for a shopper whose problem survived the fixes. An issue opens when the points reach your setting.

### How many reports open an issue

Set this per store in the **When reports become an issue** card on the Site issues page. It always takes at least 2 different shoppers.

| Setting | An issue opens with | Or as few as |
|---|---|---|
| 2 points | 2 shoppers | |
| 3 points (default) | 3 shoppers | 2 shoppers, when the fixes did not help one of them |
| 4 points | 4 shoppers | 2 shoppers, when the fixes helped neither |
| 5 points | 5 shoppers | 3 shoppers, when the fixes did not help two of them |

Use 2 for a store with few visitors, where three reports in six hours may never happen. Raise it if you are told about problems that turn out to be nothing. A change applies to new reports and leaves open issues open.

## How you are told

You are told once per issue, when it opens.

- **Email**, to the store's owner and to the people in your organisation who receive store alerts (Settings → Email). It has the number of shoppers, how many of them still had the problem after trying the fixes, the time span and what they wrote.
- **Pulsar**, if your account monitors the same site there on the Sentry plan or higher. The issue becomes a Pulsar alert, goes to your Pulsar channels, and Horizon sends no email of its own. Checkout and payment issues are raised as critical, the others as warnings. When the issue closes, the alert is resolved. Nothing needs setting up; see [Horizon site issues](https://docs.byte8.io/pulsar/docs/alerts/horizon-site-issues) in the Pulsar docs.
- **Webhook**, if you set one (below).

## Webhook

Use the webhook to send site issues to a monitoring or incident tool other than Pulsar. Set it in the **Webhook** card at the bottom of the Site issues page: enter an `https://` address, save, and copy the signing secret. The secret is shown once. **Send test** posts a `ping` so you can check the address and your signature check before a real issue arrives.

Horizon posts a JSON message when an issue opens, when more shoppers have reported it, and when it closes.

```json
{
  "id": "6af68c11-f15b-42cd-8b37-e11346e090fa",
  "event": "site_issue.opened",
  "created_at": "2026-12-06T09:09:03Z",
  "store": {
    "id": "22222222-2222-2222-2222-222222222222",
    "name": "Example Shop",
    "url": "https://shop.example.com"
  },
  "issue": {
    "id": "fc453133-75b4-4108-bd95-f9553e1d853a",
    "category": "checkout",
    "status": "open",
    "severity": "critical",
    "summary": "Cart to checkout stuck on spinner",
    "report_count": 3,
    "visitor_count": 3,
    "confirmed_count": 1,
    "first_report_at": "2026-12-06T04:07:34.624371Z",
    "last_report_at": "2026-12-06T08:47:34.629087Z",
    "closed_at": null,
    "url": "https://horizon.byte8.io/dashboard/stores/22222222-2222-2222-2222-222222222222/site-issues"
  }
}
```

| Field | Meaning |
|---|---|
| `event` | `site_issue.opened`, `site_issue.updated`, `site_issue.closed` or `ping` |
| `id` | The delivery. The same on every retry, so use it to ignore a message you already handled |
| `issue.id` | The issue. The same across opened, updated and closed, so use it as the incident key in your tool |
| `issue.status` | `open`, `resolved` (you marked it) or `expired` (12 hours without a report) |
| `issue.severity` | `critical` for checkout and payment, otherwise `warning` |
| `issue.summary` | The assistant's one-sentence description of the latest report |
| `issue.report_count` | Conversations that reported it |
| `issue.visitor_count` | Different shoppers among them |
| `issue.confirmed_count` | Shoppers among them whose problem was still there after trying the suggested fixes |

The message never contains what a shopper wrote. The `ping` message has `store` and a `message` text and no `issue`.

### Headers

| Header | Value |
|---|---|
| `X-Horizon-Event` | The event name |
| `X-Horizon-Delivery` | The delivery id |
| `X-Horizon-Timestamp` | Unix time of this attempt, in seconds |
| `X-Horizon-Signature` | `v1=` followed by the signature |

### Checking the signature

The signature is the HMAC-SHA256, in lower-case hex, of the timestamp, a full stop and the exact request body, keyed with your signing secret. Compute it over the raw body bytes, before any JSON parsing, and reject messages whose timestamp is more than five minutes old.

```python
import hashlib, hmac, time

def is_from_horizon(secret: str, headers, raw_body: bytes) -> bool:
    timestamp = headers["X-Horizon-Timestamp"]
    if abs(time.time() - int(timestamp)) > 300:
        return False
    expected = "v1=" + hmac.new(
        secret.encode(), timestamp.encode() + b"." + raw_body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, headers["X-Horizon-Signature"])
```

```js
import crypto from "node:crypto";

export function isFromHorizon(secret, headers, rawBody) {
  const timestamp = headers["x-horizon-timestamp"];
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const expected =
    "v1=" + crypto.createHmac("sha256", secret).update(`${timestamp}.${rawBody}`).digest("hex");
  const given = headers["x-horizon-signature"] ?? "";
  return (
    expected.length === given.length &&
    crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(given))
  );
}
```

### Delivery and retries

- Answer with any `2xx` status within 10 seconds. Do slow work after you have answered.
- Anything else is retried after 1 minute, 5 minutes, 30 minutes, 2 hours and 6 hours, then given up.
- Redirects are not followed. The address must be `https://` and reachable from the internet.
- The Webhook card lists the latest deliveries for 30 days, with the answer your receiver gave.
- **New signing secret** replaces the secret at once; messages are rejected by your receiver until it has the new one.

### Mapping to an incident tool

Most incident tools accept a generic event with a key, a severity and a text. A small receiver that checks the signature can forward the message like this:

| Horizon | Incident tool |
|---|---|
| `issue.id` | Incident or de-duplication key |
| `site_issue.opened` | Trigger / open |
| `site_issue.updated` | Update the same incident, or ignore |
| `site_issue.closed` | Resolve |
| `issue.severity` | Severity |
| `issue.summary` plus `store.name` | Title |
| `issue.url` | Link |

## Limits

- The assistant only hears shoppers who write to it. Site issues complement synthetic checks; they do not replace them.
- Shoppers are told apart by a hash of their network address that changes every day, so one shopper who reports before and after midnight (UTC) counts twice.
- Reports live in the conversations, so they are deleted with them after your retention period. A closed issue keeps its counts and summary.
