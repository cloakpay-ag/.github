# CloakPay

> **CloakPay is a non-custodial crypto payment gateway whose settlement output is a private, self-custodied treasury — and which keeps going past acceptance into hold/earn/spend/pay-out.**

A product line of **[Cloak](https://github.com/cloak-ag)**, built on the audited Cloak shielded-pool protocol.

## Repos
- **web** — merchant dashboard + hosted checkout (Next.js / TS)
- **payments-sdk** — invoice / blinding / payment-detection (TS; consumes `@cloak.dev/sdk`)
- **backend** — merchant service: invoice API, watcher, webhooks (Rust/axum → Cloak relay)
- **mobile** — merchant app (Expo)
- **docs** — product + merchant docs (Mintlify)

> The Cloak **protocol** (shield-pool program, relay, core SDK) lives in [cloak-ag](https://github.com/cloak-ag). **Earn** (jitoSOL + USDY) is protocol, not CloakPay-app — it lives upstream in cloak-ag.
