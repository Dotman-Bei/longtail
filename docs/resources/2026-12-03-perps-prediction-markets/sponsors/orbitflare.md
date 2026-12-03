# Sponsor: OrbitFlare (SHALLOW): free RPC perk, not a competition

Sources (2026-12-03): the event page bounty card (Chrome, primary); https://docs.orbitflare.com/authentication.md and https://docs.orbitflare.com/faqs.md (curl, primary).

## The offer (event page, verbatim)

> "Every participant gets OrbitFlare's Developer plan ($49/mo) free for one week from the start of the hackathon. That is low-latency Solana RPC and WebSocket access on our own nodes, the same infrastructure our trading customers run on, so your perps or prediction market build never waits on a public endpoint."

**How to claim (verbatim):**
> 1. "Sign up at orbitflare.com once the hackathon starts"
> 2. "Join our Discord and open a support ticket with your account email and the hackathon name"
> 3. "We upgrade you to Developer Plan for 7 days, no card required"

> "Nothing to judge here, this is infrastructure for everyone in the hackathon. Build on OrbitFlare and mention us in your submission if we helped. Solana development SDKs for Rust, TypeScript and Go plus full docs are at docs.orbitflare.com."

Discord: https://discord.gg/orbitflare. Claiming means creating an account plus a Discord ticket, so it is a **human action**.

**Timing caveat:** "free for one week from the start of the hackathon". The launch post is dated Dec 1, 2026, so the perk likely lapses around **Dec 8**, the deadline day itself. Helius (one month) is the safer RPC for a demo that must stay live during judging (through Dec 15).

## Endpoints (docs `authentication.md`)

- Regional mainnet: `https://<region>.rpc.orbitflare.com?api_key=YOUR_API_KEY`. Regions include `va`, `ny`, `la`, `slc`, `ams`, `fra`, `lon`, `jp`, `sg` (11 in total per the FAQ).
- Devnet: `https://devnet.rpc.orbitflare.com?api_key=YOUR_API_KEY` ("Do not use it for production workloads").
- Auth: the license key as an `api_key` query parameter, or an IP whitelist (license mode set in the dashboard). A request to a region outside your license returns `-32404 IP not whitelisted`.

## Limits

| Plan | RPS | TPS | Archival RPS |
|---|---|---|---|
| Free | 10 | 1 | 1 |
| Developer | 50 | 10 | 5 |

Over the limit you get HTTP `429`; use exponential backoff. WebSockets: 50 concurrent per IP; idle sockets are dropped after a few minutes, so ping every 20–30 s. All plans include the devnet endpoint, WebSocket, 11 regions and the full archive.
