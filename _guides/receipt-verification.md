---
title: Listening to Events & Verifying Receipts
category: Implementation Guide
read_time: 7 min read
summary: How to track streaming totals in the browser and verify incomingPayment URLs server-side so spoofed DOM events cannot unlock paid resources.
tags:
  - Receipt Verification
  - Security
  - MonetizationEvent
  - Open Payments
  - JavaScript
---

## Why Client-Side Events Alone Are Not Enough

A browser `monetization` event is ideal for **progressive UI enhancements**—such as hiding ad banners, displaying a "Thank you for supporting this site" badge, or incrementing a local session counter. However, because any user can dispatch synthetic DOM events in DevTools (`window.dispatchEvent(new Event('monetization'))`), never grant access to restricted downloads or paid API endpoints based solely on a client-side event.

## 1. Tracking Cumulative Session Value in the Browser

Accumulate incoming packet amounts cleanly using integer arithmetic (converting via `assetScale` to avoid floating-point rounding errors):

```javascript
let totalMinorUnits = 0;

window.addEventListener('monetization', (event) => {
  const { amountSent, incomingPayment } = event;
  if (!amountSent) return;

  // Example: scale 9 -> nano-units, scale 2 -> cents
  totalMinorUnits += Number(amountSent.value);
  document.body.classList.add('is-web-monetized');

  if (incomingPayment && !window.__verifiedReceipt) {
    window.__verifiedReceipt = true;
    verifyOnServer(incomingPayment);
  }
});
```

## 2. Server-Side Incoming Payment Verification

Each `MonetizationEvent` includes `event.incomingPayment`, an HTTPS URL pointing to the incoming payment resource on the recipient's Open Payments resource server.

Your backend can fetch that URL (using an authenticated Open Payments grant or public read endpoint where supported) to inspect `receivedAmount`:

```json
{
  "id": "https://ilp.wallet.example.ca/incoming-payments/9f8c2a1b",
  "walletAddress": "https://wallet.example.ca/publisher",
  "completed": false,
  "receivedAmount": {
    "value": "150",
    "assetCode": "CAD",
    "assetScale": 4
  }
}
```

### Verification Checklist

1. **Validate Host Origin:** Confirm the `incomingPayment` URL hostname matches your configured wallet provider's `resourceServer` before making an outbound server request (preventing SSRF).
2. **Confirm Recipient:** Verify `walletAddress` matches your own wallet address.
3. **Check `receivedAmount.value`:** Ensure the settled amount meets your threshold before issuing a download token or session unlock.

## Recommended Reading

- [Open Payments & Wallet Addresses](/standards/open-payments-pointers/)
- [Ad-free & hybrid membership](/patterns/ad-free-hybrid/)
