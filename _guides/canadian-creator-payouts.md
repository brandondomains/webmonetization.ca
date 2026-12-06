---
title: Canadian & cross-border payout operations
category: Implementation Guide
read_time: 6 min read
summary: Operational considerations for Canadian publishers and developers receiving Web Monetization and Open Payments payouts, including currency conversion and recordkeeping.
tags:
  - Canada
  - CAD & USD
  - Payouts
  - Accounting
  - Creator Operations
---

## Currency Settlement & FX Considerations

Because Web Monetization streams originate from readers worldwide, incoming payment packets frequently cross currencies (such as `USD` or `EUR` into `CAD`).

- **Wallet Asset Denomination:** Check whether your Open Payments wallet provider denominates your account natively in **CAD** or **USD**. If your wallet settles in USD and withdraws to a Canadian bank account, compare the provider's foreign-exchange spread against holding USD in a multi-currency business account.
- **Asset Scale Precision:** Micropayments accumulate in sub-cent units (`assetScale` of `6` or `9`). Providers batch micro-increments internally until they reach a whole cent (`0.01`) available for bank withdrawal.

## Recordkeeping & Tax Basics in Canada

> **Note:** The following is operational recordkeeping guidance for digital publishers, not formal tax or legal advice.

1. **Export Monthly Settlement Statements:** Download CSV/JSON settlement histories from your wallet provider at month-end showing gross amounts received, FX conversion rates, and withdrawal dates.
2. **Track Business Income:** For Canadian sole proprietors and corporations, Web Monetization proceeds represent business or self-employment revenue reportable on **Form T2125** (or corporate T2 schedules) in CAD using the Bank of Canada exchange rate on the settlement date if denominated in foreign currency.
3. **GST/HST Place-of-Supply Rules:** Digital services supplied to non-residents of Canada are generally zero-rated (`0%`), whereas domestic Canadian supplies may count toward the `$30,000` small-supplier registration threshold. Keep country-level or provider-level payout records organized from day one.

## Recommended Reading

- [Open Payments & Wallet Addresses](/standards/open-payments-pointers/)
- [Listening to Events & Verifying Receipts](/guides/receipt-verification/)
