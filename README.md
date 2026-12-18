# Virtual Card Webhook Idempotency & Spend-Cap Guard (WEX Concept)

> **Prototype note:** I was checking out WEX's virtual card APIs and realized that adding idempotent settlement webhook deduplication plus pre-auth MCC and spend-cap variance checks would stop duplicate clearing callbacks from drifting AP ledgers. So I built this quick prototype on sample data to show how it fits right into WEX. Would love to hear what you think!

An unofficial concept prototype by **Khushboo Malik** for **WEX**.

## What it does
- Enforces single-use virtual card (VCN) spend caps and Merchant Category Code (MCC) rules before clearing.
- Compares **Naive** vs **Idempotent** webhook consumers using composite `(vcn_id, event_id, state_rank)` keys when duplicate clearing or out-of-order reversal callbacks arrive.
- Computes supplier-invoice vs settled-amount tie-out variance using synthetic payloads and masked API tokens.

## Live Demo
https://khushboo-malik.github.io/wex-vcn-webhook-reconcile/
