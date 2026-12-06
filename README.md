# WebMonetization.ca

A structured, hub-first engineering reference for open web monetization standards, payment pointers, Interledger settlement, and sustainable creator business models. Built with Jekyll for GitHub Pages.

## Structure

- `_standards/` — Protocol and browser specifications: Web Monetization API (`<link rel="monetization">`), Open Payments & Payment Pointers, Interledger Protocol (ILP), and W3C Web Payments / Payment Request API
- `_guides/` — Implementation guides: adding `<link rel="monetization">` to HTML, verifying receipts and handling `MonetizationEvent` streams, probabilistic revenue sharing (`revshare`), and Canadian & international creator payouts
- `_patterns/` — Monetization architecture patterns: micro-tipping & streaming payments, frictionless article unlocks, ad-free & hybrid membership tiers, and open-source & documentation sponsorship
- `search.json` — Build-time JSON index powering instant client-side search across all pages and collections

## Run locally

```bash
bundle install
bundle exec jekyll serve
```
