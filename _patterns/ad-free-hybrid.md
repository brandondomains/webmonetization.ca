---
title: Ad-free & hybrid membership
category: Monetization Pattern
read_time: 6 min read
summary: Combining Web Monetization with ad removal, bonus downloads, and traditional memberships using progressive enhancement.
tags:
  - Ad-Free
  - Hybrid Membership
  - Progressive Enhancement
  - Publishing
  - Patterns
---

## Progressive Enhancement Over Hard Paywalls

Hard paywalls block search indexing, frustrate social sharing, and turn away first-time readers. A **hybrid progressive enhancement model** keeps core articles open to everyone while rewarding Web Monetized visitors automatically:

- **Automatic Ad Removal:** Suppress display ads and sponsored banners the moment a valid `monetization` event arrives (or immediately when `link.relList.supports('monetization')` is detected, confirmed by incoming events).
- **Supporter Perks:** Unlock downloadable starter templates, high-resolution diagrams, or clean EPUB/PDF exports for active Web Monetization sessions.
- **Unified Supporter Status:** Treat Web Monetized visitors on par with entry-tier newsletter members so readers can choose whichever payment method suits them best.

## Avoiding Layout Shift (CLS) When Hiding Ads

If your site displays ads to non-monetized visitors, avoid injecting ad scripts synchronously before checking for Web Monetization. Wait a short grace window (`1500ms`) on initial load so monetized visitors never see an ad flash and collapse:

```javascript
let monetized = false;
window.addEventListener('monetization', () => {
  monetized = true;
  document.documentElement.dataset.monetized = 'true';
}, { once: true });

setTimeout(() => {
  if (!monetized) {
    // Load fallback ad slot only for non-monetized sessions
    initFallbackAdSlot();
  }
}, 1500);
```

## Recommended Reading

- [Listening to Events & Verifying Receipts](/guides/receipt-verification/)
- [W3C Payment Request API](/standards/web-payments-api/)
