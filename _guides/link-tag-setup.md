---
title: Adding Web Monetization to HTML & Jekyll
category: Implementation Guide
read_time: 6 min read
summary: Step-by-step instructions for adding wallet address link tags to static HTML, Jekyll templates, CSP headers, and multi-author layouts.
tags:
  - HTML Setup
  - Jekyll
  - Content Security Policy
  - Wallet Address
  - Quickstart
---

## 1. Obtain an Open Payments Wallet Address

Before adding markup to your site, register an account with an Open Payments–compatible wallet provider that issues an HTTPS wallet address (for example, `https://wallet.example.ca/yourname`). Verify that requesting the URL with `Accept: application/json` returns a valid JSON wallet descriptor.

## 2. Site-Wide Jekyll Configuration

In a Jekyll site, store your default wallet address in `_config.yml` so every layout can inherit or override it cleanly:

```yaml
# _config.yml
monetization:
  wallet: "https://wallet.example.ca/publisher"
```

Then render the `<link>` tag inside `_layouts/default.html` within `<head>`, allowing individual posts or pages to specify a custom `page.wallet` in front matter:

```liquid
{% raw %}{% assign active_wallet = page.wallet | default: site.monetization.wallet %}
{% if active_wallet %}
  <link rel="monetization" href="{{ active_wallet }}">
{% endif %}{% endraw %}
```

## 3. Content Security Policy (`monetization-src`)

If your site enforces a strict **Content Security Policy (CSP)**, allow your wallet host in the `monetization-src` directive (with `default-src` fallback awareness):

```http
Content-Security-Policy: default-src 'self'; monetization-src https://wallet.example.ca;
```

## 4. Testing Without Spending Real Funds

1. Install a Web Monetization–compatible browser extension or test harness in a staging browser profile.
2. Open DevTools Console and attach a listener:
   ```javascript
   window.addEventListener('monetization', (e) => console.log('Monetized:', e.detail || e));
   ```
3. Confirm the event fires within a few seconds of page load and pauses when you switch to another browser tab.

## Recommended Reading

- [Web Monetization API](/standards/web-monetization-api/)
- [Listening to Events & Verifying Receipts](/guides/receipt-verification/)
- [Probabilistic revenue sharing](/guides/probabilistic-revshare/)
