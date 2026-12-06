---
title: Open Payments & Wallet Addresses
spec_tag: Open Payments / GNAP
category: Protocol & Standard
read_time: 7 min read
summary: Understanding HTTPS wallet addresses (payment pointers), JSON-LD account discovery, incoming payment resources, and GNAP authorization grants.
tags:
  - Open Payments
  - Wallet Addresses
  - Payment Pointers
  - GNAP
  - REST APIs
---

## From `$` Payment Pointers to HTTPS Wallet Addresses

Historically, Interledger accounts were written using the `$` shorthand syntax (`$wallet.example.ca/alice`). Modern **Open Payments** and **Web Monetization** specifications standardize directly on canonical **HTTPS URLs**:

```text
Legacy syntax:  $wallet.example.ca/alice
Canonical URL:  https://wallet.example.ca/alice
```

When a client or browser sends an `Accept: application/json` GET request to a wallet address URL, the account servicing entity (wallet provider) returns a JSON metadata document describing its Open Payments capabilities:

```json
{
  "id": "https://wallet.example.ca/alice",
  "publicName": "Alice Publisher",
  "assetCode": "CAD",
  "assetScale": 2,
  "authServer": "https://auth.wallet.example.ca/",
  "resourceServer": "https://ilp.wallet.example.ca/"
}
```

## Core Resource Model

Open Payments defines a clean separation between **account discovery**, **authorization**, and **payment execution**:

1. **Wallet Address:** Public HTTPS endpoint identifying an account, its currency (`assetCode`), decimal precision (`assetScale`), and authorization server.
2. **Incoming Payment:** A time-bounded receiving container created on the recipient's resource server. Web Monetization providers stream funds into an incoming payment URL and expose that URL via `event.incomingPayment`.
3. **Quote:** A locked foreign-exchange and fee calculation between a sender's asset and a receiver's asset.
4. **Outgoing Payment:** An authorized disbursement executed from the sender's wallet after explicit user consent.

## Scoped Authorization via GNAP

Open Payments uses **GNAP (Grant Negotiation and Authorization Protocol)** rather than static API keys. A user's Web Monetization agent requests a narrowly scoped grant—for example, permission to send up to `$5.00 CAD/month` across monetized sites—keeping credentials isolated inside the wallet provider.

## Recommended Reading

- [Web Monetization API](/standards/web-monetization-api/)
- [Interledger Protocol (ILP)](/standards/interledger-protocol/)
- [Listening to Events & Verifying Receipts](/guides/receipt-verification/)
