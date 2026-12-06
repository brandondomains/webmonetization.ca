---
title: Interledger Protocol (ILP)
spec_tag: ILPv4 / STREAM
category: Protocol & Standard
read_time: 6 min read
summary: How the Interledger Protocol routes packetized micro-value across independent ledgers, banks, and currencies using cryptographic conditional transfers.
tags:
  - Interledger
  - ILPv4
  - STREAM
  - Micropayments
  - Settlement
---

## Why Packetized Value Routing Matters

Card networks and traditional ACH rails carry fixed per-transaction minimums and interchange fees that make a `$0.002` payment economically impossible. **Interledger (ILPv4)** applies the packet-switching architecture of the Internet (IP) to money: large payments are broken into tiny **ILP packets** that traverse a network of connectors and settle bilaterally across existing payment rails.

## The Four-Layer Interledger Stack

| Layer | Protocol | Role |
| :--- | :--- | :--- |
| **Application** | Web Monetization / Open Payments | Defines who is paying whom, UI events, and incoming payment receipts |
| **Transport** | **STREAM** | Multiplexes value and data over an ILP connection, handles flow control, and generates shared secrets |
| **Interledger** | **ILPv4** | Routes `Prepare`, `Fulfill`, and `Reject` packets across connectors using hierarchical ILP addresses |
| **Ledger** | Bank rails, mobile money, digital wallets | Bilateral settlement between adjacent connectors |

## Cryptographic Fulfillment (`Prepare` → `Fulfill`)

Every ILP packet contains a SHA-256 **execution condition**. Intermediate connectors forward the packet across currencies (e.g., `CAD → USD → EUR`), locking funds conditionally at each hop. Only when the final recipient's STREAM endpoint receives the packet and reveals the matching **fulfillment preimage** do all hops release funds atomically—eliminating counterparty risk during multi-hop routing.

## Recommended Reading

- [Open Payments & Wallet Addresses](/standards/open-payments-pointers/)
- [Streaming micropayments & tipping](/patterns/streaming-micropayments/)
