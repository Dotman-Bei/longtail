# Sponsor: Helius (SHALLOW): free RPC perk, not a competition

Sources (2026-12-03): the event page bounty card (Chrome, primary); https://www.helius.dev/docs/billing/plans.md, https://www.helius.dev/docs/billing/rate-limits.md and https://www.helius.dev/docs/api-reference/endpoints.md (curl, primary).

## The offer (event page, verbatim)

> "Every participant gets Helius's Developer plan ($49/mo) free for one month. That is 10M credits a month, 50 requests per second and staked connections on our own infrastructure, so your perps or prediction market build never waits on a public endpoint."

**How to claim (verbatim):**
> 1. "Sign up for a free account at dashboard.helius.dev"
> 2. "Message Brady on Telegram at @bradyowen with the email you signed up with, and ask for access"
> 3. "We upgrade that account to the Developer plan for one month"

> "Nothing to judge here, this is infrastructure for everyone in the hackathon. Build on Helius and mention us in your submission if we helped. Docs, SDKs and guides are at helius.dev/docs."

Claiming means creating an account and messaging someone, so it is a **human action** (a Step-3 concierge gate). The extractor did not sign up.

## Endpoints (docs `api-reference/endpoints.md`)

- Mainnet: `https://mainnet.helius-rpc.com/?api-key=YOUR_API_KEY` (staked connections by default on paid plans)
- Devnet: `https://devnet.helius-rpc.com/?api-key=YOUR_API_KEY`
- WebSocket: `wss://mainnet.helius-rpc.com/?api-key=…` / `wss://devnet.helius-rpc.com/?api-key=…`
- `staked.helius-rpc.com` is deprecated.

## Limits (docs `billing/plans.md`)

| | Free | Developer |
|---|---|---|
| Price | $0/month | $49/month |
| Monthly credits | 1M | 10M |
| RPC rate limit | 10 req/s | 50 req/s |

- `getProgramAccounts` costs **10 credits** per request (most calls cost 1). This matters for the pm-AMM, where `fetchAllMarkets` is a gPA over ~4,900 devnet markets: cache it.
- A plans-table row reads "Devnet / Devnet / Devnet + Mainnet / Devnet + Mainnet" for some feature. The row label was lost in our text extraction, so it is **unverified** which feature is devnet-only on Free/Developer (gap; it doesn't affect standard RPC, which has both endpoints).

## Use in this campaign

- Put the key in an env var only (e.g. `HELIUS_RPC_URL`), never in the repo. A browser-exposed `NEXT_PUBLIC_*` RPC URL makes its quota public (pm-AMM MAINNET.md warns about exactly this): use a separate front-end key or a server proxy.
