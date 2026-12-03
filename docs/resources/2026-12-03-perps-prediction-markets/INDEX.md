# Resource pack: Perps and Prediction Markets (Solana Foundation), 2026-12-03

Step 0a (resource-extractor). Extracted by `claude-opus-5-5` on 2026-12-03. Read-only: no logins, forms, registrations or funds. **idea-forge reads this pack as its primary source.**

## Contents

| File | What |
|---|---|
| [event.md](event.md) | deadline (Tue 2026-12-08 16:00 EST = 21:00 UTC = 22:00 WAT), prizes, verbatim judging (no weights published), judges, eligibility, submission, testnet/mainnet, cross-source conflicts |
| [tracks.md](tracks.md) | the main track + 3 bounty cards (1 competitive: pm-AMM; 2 RPC perks), min bars, overlap |
| [sponsors/spark-predict-pm-amm.md](sponsors/spark-predict-pm-amm.md) | **DEEP**: brief verbatim, addresses per network, live on-chain stats, SDK signatures, integration model, fees, examples, gotchas, open questions |
| [sponsors/helius.md](sponsors/helius.md) | shallow: claim steps, endpoints, limits |
| [sponsors/orbitflare.md](sponsors/orbitflare.md) | shallow: claim steps, endpoints, limits, one-week expiry caveat |
| [prior-art.md](prior-art.md) | same-platform winners (Stocklana), shipped Solana PM and perps products, Colosseum PM winners, white space |
| `../../tollgate/2026-12-03-tollgate.md` | campaign tollgate (Stage 0) |

## Ten facts idea-forge must not get wrong

1. Deadline **Tue 2026-12-08 16:00 ET (EST) = 21:00 UTC = 22:00 WAT**; edits allowed until then; judging through Dec 15. Build window ≈ Dec 1 → Dec 8 (launch post Dec 1).
2. Main-track judging is one question plus four looked-for qualities, with **no published weights**.
3. Main track: 6 ranked prizes from one $50,000 pool; the five categories are not separate tracks.
4. pm-AMM bounty: $1,000 **investment** + Backable raise support (≤$25k); **Traction is the biggest weight**; the pm-AMM must be **core, not a mock**; public repo + short demo required; no winner if no one qualifies.
5. pm-AMM program `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` is **live on both devnet and mainnet** (same id; verified via RPC). Collateral: devnet mUSDC `3WQ8…MEWZ`; mainnet USDC `EPjF…Dt1v`.
6. Mainnet pm-AMM usage today is tiny (13 markets, 147 txs ever); devnet is crowded with hackathon traffic (4,917 markets).
7. **Whether devnet trades count as "Traction" is unanswered.** Ask Spark (t.me/sparkdotfun/4496, @mathis_btc). Mainnet traction needs real USDC, a human-only spend.
8. Integration is SDK-only (`@pm-amm/sdk` 0.2.0, TS); no Rust needed. The market creator earns 50% of the 2% swap fee and is the (manual) resolver; there is no oracle.
9. Key SDK traps: `send.swap` and `send.redeemPair` take raw 6-dp units; use `pm-amm-helpers.ts` quotes (else `SlippageExceeded 6007`); `ix.swap` needs both ATAs; CJS/ESM `BN` issue; browser Buffer polyfill.
10. The judges are Phoenix (perps exchange), World ("Trade Everything") and Solflare (wallet) "and more". The previous event's winners on this platform were concrete products, many live on mainnet.

## Provenance

| # | Source | Fetched | Tool | Primary? | Confidence / gaps |
|---|---|---|---|---|---|
| 1 | https://hackathons.solana.com/hackathons/perps-and-prediction-markets | 2026-12-03 | Chrome (`get_page_text`; `<details>` cards opened via JS) | primary | High. The page has no `<time>` element, so the UTC/WAT conversion is ours. Counters: 1,412 registered, 99 submissions. The submit form was not opened |
| 2 | https://x.com/solana/status/2127781103926952198 (launch post / "launch video") | 2026-12-03 | Chrome | primary | Post text and date read. **Video not transcribed** (gap) |
| 3 | https://hackathons.solana.com/showcase | 2026-12-03 | Chrome | primary | High; 33 Stocklana projects; no winners yet for this event |
| 4 | https://predict-pm-amm.dev/ | 2026-12-03 | Chrome | primary | High |
| 5 | https://predict-pm-amm.dev/hackathon.md | 2026-12-03 | curl | primary | High. Its §8 "Judging … at the jury's discretion" reads generic and conflicts with the bounty brief (#1 wins) |
| 6 | https://predict-pm-amm.dev/llms.txt | 2026-12-03 | curl | primary | High: full SDK surface |
| 7 | https://predict-pm-amm.dev/burner/README.md | 2026-12-03 | curl | primary | High |
| 8 | github.com/sparkfun-labs/pm-amm: README, MAINNET.md, HACKATHON.md, doc/api-reference.md, repo metadata, open issues | 2026-12-03 | `gh api` | primary | High. Repo last pushed 2026-10-15; open issues #6, #7, #10, #11, #12 |
| 9 | npm `@pm-amm/sdk` | 2026-12-03 | `npm view` | primary | 0.2.0 latest; tarball not inspected (DAO-address check is open) |
| 10 | Solana JSON-RPC, mainnet-beta + devnet (`getAccountInfo`, `getProgramAccounts`, `getSignaturesForAddress`) | 2026-12-03 ~17:15 UTC | curl | primary | High for counts. Market names are a heuristic ASCII decode. **USDC volume / fees not computed** (gap) |
| 11 | https://metadao.fi/decisions/predict-002 | 2026-12-03 | Chrome | primary | High; older than the brief (2026-09-25); conflicts recorded in event.md |
| 12 | https://justspark.fun/ | 2026-12-03 | Chrome | primary | Medium: live tickers; some counters rendered as "0" (animated) |
| 13 | https://t.me/sparkdotfun/4496 | 2026-12-03 | curl (widget) | — | **Gap:** a group message that doesn't render without the app |
| 14 | x.com/Predict_PM_AMM, x.com/JustSparkIdeas | — | — | — | **Gap:** not read (login wall) |
| 15 | https://www.phoenix.trade/ | 2026-12-03 | Chrome (curl DNS failed) | primary | High: live market snapshot |
| 16 | https://world.xyz/, https://solflare.com/ | 2026-12-03 | curl (title/meta only) | primary | Low depth: titles only; World's product not explored |
| 17 | docs.orbitflare.com: authentication.md, faqs.md, quickstart.md | 2026-12-03 | curl | primary | High |
| 18 | helius.dev/docs: billing/plans.md, billing/rate-limits.md, api-reference/endpoints.md | 2026-12-03 | curl | primary | High; one plans-table row label unreadable (noted) |
| 19 | WebSearch: Solana prediction markets; Solana perps; Jupiter/Kalshi/DFlow; Colosseum winners; OrbitFlare; Helius | 2026-12-03 | WebSearch (standard) | secondary | Medium–low: SEO-heavy results. Prior-art rows from these are marked secondary |
| 20 | https://pm-amm-devnet.vercel.app/ | 2026-12-03 | curl (title/meta) | primary | Title "pm-amm — Prediction Markets on Solana"; the app itself was not exercised |

## Open gaps (carry forward)

- Does devnet activity count as pm-AMM traction? (Ask the sponsor; it decides the whole traction strategy.)
- The launch video's content; individual judge names; the submit-form fields (Step 3 reads them in the session).
- USDC volume and fees on pm-AMM mainnet; any public mainnet pm-AMM front-end or analytics.
- Whether npm `@pm-amm/sdk@0.2.0` uses the post-Sprint-25 protocol DAO (MAINNET.md flags `0.1.0` as stale).
- Hedgehog / Drift BET current status (secondary only).
