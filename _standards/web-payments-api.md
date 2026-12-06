---
title: W3C Payment Request API
spec_tag: W3C Recommendation
category: Protocol & Standard
read_time: 6 min read
summary: Comparing discrete checkout payments via the W3C Payment Request API with continuous background streaming via the Web Monetization API.
tags:
  - Payment Request API
  - W3C
  - Checkout
  - Browser Standards
  - Architecture
---

## Two Complementary Browser Payment Standards

Both the **Payment Request API** and the **Web Monetization API** are W3C standards aimed at reducing payment friction on the web, but they solve fundamentally different transaction shapes:

| Dimension | Web Monetization API | Payment Request API |
| :--- | :--- | :--- |
| **Transaction Model** | Continuous micropayment stream + instant small tips | Discrete, explicit single checkout transaction |
| **User Interaction** | Passive once browser wallet is funded (zero popups per page) | Modal browser payment sheet requiring explicit confirmation |
| **Typical Amounts** | Fractions of a cent per second up to a few dollars | Fixed prices (`$5`, `$25`, `$120`) for products or subscriptions |
| **Setup Complexity** | Single `<link rel="monetization">` tag in HTML | JavaScript `new PaymentRequest(...)` + payment processor backend |
| **Best Fit** | Articles, documentation, audio/video streams, open datasets | E-commerce carts, annual memberships, digital goods |

## Combining Both in a Hybrid Stack

Many independent publishers use **Web Monetization** to monetize casual readers passively (removing ads and unlocking reader perks automatically) while offering **Payment Request API** or standard checkout for annual memberships and physical merchandise.

## Recommended Reading

- [Web Monetization API](/standards/web-monetization-api/)
- [Ad-free & hybrid membership](/patterns/ad-free-hybrid/)
