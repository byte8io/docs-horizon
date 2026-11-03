---
sidebar_position: 5
title: Knowledge Gaps
description: See which questions shoppers asked that your store has not published an answer to, and turn them into FAQ entries.
keywords: [knowledge gaps, faq, unanswered questions, shopper assistant, customer questions, knowledge pages]
---

# Knowledge Gaps

Every time the shopper assistant has to say "we haven't published that", or hands a shopper over to your team because your pages do not cover their question, it records the question. The **Knowledge gaps** page, under each store, groups those records by topic so you can see what shoppers keep asking and answer it once, on your own pages.

Open it from a store's page with the **Knowledge gaps** button.

## What counts as a gap

The assistant records a gap when the information a shopper wanted is not in what you publish: your Knowledge Pages (FAQ, delivery, returns, payment pages), store details and shipping settings. Typical examples from a real store: whether delivery to a parcel locker is possible, whether an opened pack can be returned, from which basket value delivery is free.

It does **not** record a gap for cases that need a person by design: order status for an order it could not verify, changing or cancelling an order, complaints, refunds and goodwill. Those are handovers, not missing information.

Each record carries:

- a **category**: delivery, payment, returns, product information, availability, pricing, account, age verification, store & contact, or other;
- a short **topic** in the shopper's language, which is what the page groups by;
- the shopper's **question as written**;
- a **reason**: nothing published, or a page exists but does not cover this case.

## The report

For the selected window (7, 30 or 90 days) the page shows how many conversations there were, how many hit a gap, and a table of topics: how often each was asked, in how many conversations, when it was last seen, and the reason mix. Expand a topic to read the actual questions; each links to the conversation.

Topics are ordered open first, then by how often shoppers hit them.

## From gap to FAQ entry

1. **Copy FAQ draft** puts every open topic on the clipboard as Markdown: a heading per topic, the shoppers' own wording as the question, and an empty answer line. Paste it into your FAQ page in Magento and fill in the answers.
2. Make sure the page is one of the assistant's **Knowledge Pages** (*Stores › Configuration › Byte8 › Horizon › AI Shopping Assistant*), or has a URL key or title the auto-detection recognises (FAQ, delivery, returns, payment, contact and their German, French, Spanish, Italian and Dutch equivalents).
3. **Mark resolved** on the topic. It drops to the bottom of the list. If shoppers ask about it again after that, the topic comes back as **Asked again**, which usually means the page is there but does not actually answer the question.

## Privacy

The report contains only the assistant's own topic labels and the shopper's question text, which the assistant already stores with the conversation. No names, email addresses or order numbers are added.
