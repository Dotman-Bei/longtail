# Tracks and bounties

Source: https://hackathons.solana.com/hackathons/perps-and-prediction-markets (Chrome, all three bounty cards expanded, 2026-12-03). Prize amounts and criteria are verbatim; full text is in `event.md` and `sponsors/*.md`.

| # | Track / bounty | Sponsor | Prize | Competitive? | Minimum bar to qualify | Required tech |
|---|---|---|---|---|---|---|
| 1 | **Main track** | Solana Foundation | $50,000 total: 1st $9,900 · 2nd $9,000 · 3rd $8,500 · 4th $8,000 · 5th $7,500 · 6th $7,100 | yes, "judged across every submission" | "a perpetuals or prediction markets product on Solana"; registered; ≥1 link ("GitHub, live demo, or video"); "built during the hackathon"; one submission per team | Solana. Any stack; the categories are below |
| 2 | **Best use of the pm-AMM by PREDICT** | Spark ($PREDICT treasury, futarchy proposal #002) | "$1,000 investment in the winning project (not a grant), plus support from the Spark team to raise up to $25,000 on Backable" | yes, judged and paid by Spark; "If no submission meets the eligibility bar, no winner will be selected." | "The pm-AMM must be a core part of the product, not a side feature or a mock." "Working code with a public repo and a short demo." | `@pm-amm/sdk` over program `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` (devnet + mainnet). See `sponsors/spark-predict-pm-amm.md` |
| 3 | Free RPC for All Hackathon Participants | OrbitFlare | Developer plan ($49/mo) free for one week | **no**: "Nothing to judge here" | claim via orbitflare.com signup + Discord ticket | optional: "mention us in your submission if we helped" |
| 4 | Free Helius RPC for All Hackathon Participants | Helius | "1 month of Helius Developer plan" ($49/mo) | **no**: "Nothing to judge here" | claim via dashboard.helius.dev signup + Telegram @bradyowen | optional: "mention us in your submission if we helped" |

## Main-track problem statement and categories (verbatim)

> "Perpetuals and prediction markets already trade on Solana. Build what makes them better, easier or more useful:"

| Category | Examples given |
|---|---|
| Perpetuals | "perp DEXs and order books, margin and risk engines, liquidations and keepers" |
| Prediction markets | "new market designs, AMMs and market makers, resolution and oracles, tools for creating markets" |
| Trading | "terminals, aggregators and routers, bots and agents, mobile trading" |
| Infrastructure | "price feeds, data and analytics, risk dashboards, settlement" |
| Consumer | "social and copy trading, markets inside the apps people already use" |

> "Pick one wedge and make it excellent."

The categories are **not separate prize tracks**: one ranked pool of 6 prizes covers all of them.

**Main-track judging** (verbatim; no weights published): "could this be a real product that people will actually use? Judges look for a real user and problem, a working end-to-end demo, a reason it belongs on Solana, and quality of execution." Judges: World, Phoenix, Solflare "and more".

## pm-AMM bounty judging (verbatim order; only #1 has a stated weight)

1. Traction **(biggest weight)**: "number of users, trades, volume, and fees generated on the pm-AMM. Show us the numbers."
2. Why the pm-AMM: versus "order book, LMSR, constant-product AMM, parimutuel…"
3. Narrative
4. Depth of pm-AMM integration
5. Product today: "it should work end to end"
6. Standalone potential

## Overlap

One build can enter both #1 and #2: a prediction-market product with the pm-AMM at its core fits the main track's "Prediction markets: new market designs, AMMs and market makers, … tools for creating markets", and also "Consumer: markets inside the apps people already use". Nothing on the page forbids winning both. The pm-AMM pays its market creator 50% of the 2% swap fee, which gives a product a revenue model to argue "real product".
