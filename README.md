# VeilSwap Open Data

Open datasets and verification tooling from **[VeilSwap](https://veilswap.io)** — a no-account instant swap aggregator with native **Monero (XMR)** and **Zcash (ZEC)** support across 68 networks.

## Datasets

- **[Hourly measured swap costs (all-in)](https://veilswap.io/data/latest.csv)** — CSV refreshed hourly: every integrated provider × 10 corridors (BTC, ETH, USDT-TRC20, USDT-ERC20 ↔ XMR, ZEC) × 3 trade sizes ($100 / $1k / $10k). Includes corridors where we are the most expensive option and hours when no provider is worth routing to. Methodology write-up: [What a no-KYC swap actually costs](https://veilswap.io/blog/what-a-no-kyc-swap-actually-costs-december-8).

## Public verification

Every order placed through the aggregator gets a public verification page with both payin and payout on-chain hashes: [veilswap.io/verify](https://veilswap.io/verify).

## Developer access

- Keyless quote API: `GET https://veilswap.io/api/quote?from=<asset>&to=<asset>&amount=<n>` — [docs](https://veilswap.io/docs)
- No account, no KYC at normal limits, fixed rates locked at order creation
- Integrate as a payment rail with one wallet address + one link: [veilswap.io/integrate](https://veilswap.io/integrate)

## Honest limits

Early-stage project: frontend is not open source yet, no legal entity yet, first-party liquidity comes from partner pools. We publish our weak spots on purpose — a cost comparison engine that hides where comparison fails is not doing comparison.

---
*Datasets are CC0. Quote freely; attribution appreciated but optional.*
