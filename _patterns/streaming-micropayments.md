---
title: Streaming micropayments & tipping
category: Monetization Pattern
read_time: 6 min read
summary: Designing respectful, continuous per-second reading support paired with instant one-time tips without checkout interruptions.
tags:
  - Streaming Micropayments
  - Micro-Tipping
  - Reader UX
  - Active Tab
  - Patterns
---

## How Continuous Streaming Works

When a Web Monetized visitor opens an article, their browser extension or built-in wallet initiates a low-rate payment stream (for example, `$0.36/hour`, or `$0.0001/second`).

- **Visibility-Aware Pausing:** Browsers automatically pause streaming when the tab loses focus or the device screen locks, ensuring readers only pay for active engagement.
- **Instant One-Time Tips:** In addition to passive per-second streaming, compatible wallets allow readers to send an immediate `$0.25` to `$5.00` tip with a single click—without leaving the page or re-entering card details.

## UX Guidelines for Publishers

1. **Avoid Aggressive Nudges:** Keep any supporter indicator subtle—a small header badge or footer note acknowledging active support rather than modal popups.
2. **Show Tangible Appreciation:** When `MonetizationEvent` fires, smoothly transition a "Support this publication" banner into a "Supported via Web Monetization" thank-you state.
3. **Respect Reader Bandwidth:** Never poll heavy endpoints on every `monetization` event (which can fire multiple times per second); debounce UI updates to once every 1–2 seconds.

## Recommended Reading

- [Web Monetization API](/standards/web-monetization-api/)
- [Ad-free & hybrid membership](/patterns/ad-free-hybrid/)
