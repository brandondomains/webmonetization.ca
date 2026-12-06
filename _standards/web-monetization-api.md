---
title: Web Monetization API
spec_tag: W3C WICG Spec
category: Protocol & Standard
read_time: 7 min read
summary: How the W3C Web Monetization specification enables browsers to stream micropayments natively from a user's wallet to a website via HTML link elements and DOM events.
tags:
  - Web Monetization API
  - W3C
  - HTML Link Tag
  - MonetizationEvent
  - Browser Standards
---

## Overview

The **Web Monetization API** is a browser standard incubated in the W3C Web Incubator Community Group (WICG). It defines a declarative mechanism for a webpage to advertise one or more payment endpoints—called **Wallet Addresses** (formerly Payment Pointers)—and receive continuous or one-time micropayments while a user actively views the page.

Unlike traditional checkout flows or paywalls, Web Monetization operates asynchronously in the background through a browser-native provider or extension, requiring zero form submissions, credit card prompts, or account logins on the publisher's site.

## Declarative HTML Integration

A page signals Web Monetization support by placing one or more `<link rel="monetization">` elements inside its `<head>` (or dynamically in the DOM):

```html
<head>
  <meta charset="utf-8">
  <title>Example Article • WebMonetization.ca</title>
  <link rel="monetization" href="https://wallet.example.ca/publisher">
</head>
```

### Multiple Wallet Addresses & Same-Origin Iframes

- **Multiple `<link>` Tags:** Modern Web Monetization supports multiple `<link rel="monetization">` elements on the same document, allowing the user agent to split outgoing payment streams across co-authors or platform components.
- **Iframe Delegation:** Embedded `<iframe>` elements are only permitted to monetize if the parent document explicitly delegates permission via `allow="monetization"`.

## The `MonetizationEvent` Interface

When a payment packet settles into the publisher's incoming payment account, the browser dispatches a `monetization` event on the corresponding `<link>` element (which bubbles up to `window` and `document`):

```javascript
window.addEventListener('monetization', (event) => {
  const { amountSent, incomingPayment, paymentPointer } = event;
  console.log(`Received ${amountSent.value} ${amountSent.currency}`);
  console.log(`Receipt URL: ${incomingPayment}`);
});
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `amountSent` | `PaymentCurrencyAmount` | Object containing `value` (decimal string) and ISO 4217 `currency` code (e.g., `"CAD"`, `"USD"`). |
| `incomingPayment` | `USVString` | HTTPS URL of the Open Payments incoming payment resource for server-side receipt verification. |
| `paymentPointer` | `USVString` | The resolved wallet address URL that received the payment. |

## Feature Detection

Always check for `<link rel="monetization">` support before gating UI perks:

```javascript
const link = document.querySelector('link[rel="monetization"]');
const isSupported = Boolean(link && link.relList && link.relList.supports('monetization'));
```

## Recommended Reading

- [Open Payments & Wallet Addresses](/standards/open-payments-pointers/)
- [Adding Web Monetization to HTML & Jekyll](/guides/link-tag-setup/)
- [Listening to Events & Verifying Receipts](/guides/receipt-verification/)
