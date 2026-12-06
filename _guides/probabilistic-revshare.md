---
title: Probabilistic revenue sharing
category: Implementation Guide
read_time: 6 min read
summary: Splitting Web Monetization streams across multiple authors, contributors, and upstream dependencies using weighted selection or multiple link elements.
tags:
  - Revenue Sharing
  - Multi-Author
  - Contributors
  - Open Source
  - JavaScript
---

## Two Ways to Split Revenue

When an article, podcast, or open-source documentation page has multiple contributors, you can distribute Web Monetization revenue in two ways:

1. **Multiple `<link rel="monetization">` Elements:** Include one `<link>` tag per contributor in `<head>`. Compliant browsers divide the user's payment rate across all active tags on the page.
2. **Probabilistic Selection:** When splitting across many contributors with unequal weights (e.g., `70%` primary author, `20%` editor, `10%` platform infrastructure), select one wallet address per page view proportional to its weight.

## Implementing Weighted Probabilistic Selection

Over hundreds or thousands of page views, weighted random selection converges closely to exact target percentages while keeping a single active payment stream per session:

```javascript
const contributors = [
  { name: 'Primary Author', wallet: 'https://wallet.example.ca/author', weight: 70 },
  { name: 'Technical Editor', wallet: 'https://wallet.example.ca/editor', weight: 20 },
  { name: 'Open Docs Fund', wallet: 'https://wallet.example.ca/docs', weight: 10 }
];

function pickWeightedWallet(list) {
  const total = list.reduce((sum, item) => sum + item.weight, 0);
  let cursor = Math.random() * total;
  for (const item of list) {
    if (cursor < item.weight) return item.wallet;
    cursor -= item.weight;
  }
  return list[0].wallet;
}

const link = document.createElement('link');
link.rel = 'monetization';
link.href = pickWeightedWallet(contributors);
document.head.appendChild(link);
```

## Jekyll Front-Matter Pattern for Co-Authors

In static sites, define contributor weights in YAML front matter so revenue splits are transparent and auditable in version control:

```yaml
title: "Building Deterministic Offline Sync"
revshare:
  - wallet: "https://wallet.example.ca/alice"
    weight: 60
  - wallet: "https://wallet.example.ca/bob"
    weight: 40
```

## Recommended Reading

- [Adding Web Monetization to HTML & Jekyll](/guides/link-tag-setup/)
- [Open-source & docs funding](/patterns/oss-docs-funding/)
