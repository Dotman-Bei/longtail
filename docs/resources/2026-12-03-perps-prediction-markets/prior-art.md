# Prior art: shipped products, past winners, white space

Fetched 2026-12-03. **Primary** = read directly on the product or organiser site. **Secondary** = search-result summaries or press, unverified. The "gap it leaves" column is **our reading**, offered as input to idea-forge, not a sourced fact.

## A. Same platform, previous event: "Stocklana" winners (primary)

Source: https://hackathons.solana.com/showcase (Chrome). This is the same organiser and site, so it is the best signal of what these judges reward. The filter "Perps and Prediction Markets" has no winners yet.

| Place | Project | One-line (verbatim, trimmed) |
|---|---|---|
| 1st · $35,000 | Roster Finance | "Stock leverage without margin liquidation. Fully collateralized options on tokenized stocks … Oracle-free settlement. 14 markets live on Solana" |
| 2nd · $20,000 | Draw | "Spend your tokenized shares without selling them." |
| 3rd · $15,000 | Neo | "a personal finance app that gives anyone outside the US access to US stocks" |
| #4 · $15,000 | CRESCO | "gives young people real financial agency inside family-set boundaries" |
| #5 · $15,000 | Xorr Finance | "AI agents that trade tokenized US stocks on Solana for you … Live on mainnet" |
| Sponsor winners | "Best Use of Meteora DBC": Plinto, Juno, Continuity, BubbleStocks, Gabox · "Best use of Pyth market data": Coupon · "Best Use of PreStocks": Precall IPO, AgarIPO.com, Pretape · "Best Use of Tessera, Pre-IPO stocks": Tearsheet · "Stocknized Agent on Clawpump": Afterhours | Several say "Live on Solana mainnet" or "live on mainnet" |

**Pattern:** the winners are concrete consumer or finance products with one clear user and one clear wedge, and many advertise **live on mainnet**. That matches this event's "could this be a real product that people will actually use?". The showcase also lists a 33rd entry, "GoBull … track alpha … across stocks, crypto & prediction markets".

## B. Shipped Solana prediction-market products

| Name | One-line | Tech / model | Link | Src | Gap it leaves (ours) |
|---|---|---|---|---|---|
| **Predict pm-AMM** (the bounty sponsor) | open pm-AMM engine; reference app on devnet; mainnet "trust-based POC" | Anchor program + TS SDK; AMM with uniform LVR; manual resolution | https://predict-pm-amm.dev · https://pm-amm-devnet.vercel.app | primary | no consumer product on top; **13 mainnet markets, ~147 txs ever**; no oracle; no mainnet front-end found |
| **Jupiter Prediction** (Kalshi via DFlow; Polymarket integration) | prediction markets inside Jupiter; Kalshi markets tokenized on Solana via DFlow; Polymarket contracts in-app (announced 2026-02-01) | hybrid RFQ over Kalshi's off-chain order book; Polymarket integration | https://solana.com/news/dflow-prediction-markets-api · https://www.theblock.co/news/defi/2026-02-01-jupiter-polymarket-solana-387945 · https://news.kalshi.com/p/kalshi-solana-tokenized-predictions | secondary | curated, regulated event lists; nobody can create a long-tail market; liquidity sits off-chain |
| **DFlow Prediction Markets API** | "the first tokenization layer bringing Kalshi's prediction markets to Solana" (2025-12-01) | API + tokenized outcome tokens | https://solana.com/news/dflow-prediction-markets-api | secondary | an infrastructure layer, Kalshi-curated |
| **Drift BET** | prediction-market module of Drift (sports and events) | inside the Drift perps/margin engine | https://madeonsol.com/blog/solana-prediction-markets-guide | secondary | press reports a Drift exploit ("over $285M"; unverified), so trust is a talking point |
| **Hedgehog Markets** | create and trade markets on "nearly any real-world event"; permissionless | Solana-native | https://madeonsol.com/compare/hedgehog-markets-vs-triad-markets | secondary | current status unverified ("pre-launch or limited beta" per one 2026 guide) |
| **Triad Markets**, Purebet, Smort, Gamba, BetDEX, SportBet.one, Pythia, Ride Markets, Trepa | smaller or niche (sports, parlay, sentiment) | various | https://solanacompass.com/projects/category/rwa/prediction-markets · https://defillama.com/protocols/prediction-market/solana | secondary | fragmented; mostly order-book or parimutuel; none found on an LVR-aware AMM |

## C. Shipped Solana perps (context for the main track)

| Name | One-line | Link | Src | Note |
|---|---|---|---|---|
| **Phoenix** (a judge) | "Trade Crypto, Stock & Pre-IPO Perps on Solana"; order book; SOL-PERP 24h vol $14.9M, OI $2.4M read 2026-12-03 | https://www.phoenix.trade/ | primary | a judge, so a Phoenix integration or tooling is legible to them |
| **Jupiter Perps** | the largest Solana perps venue by cumulative volume (~$510B cited) | https://cryptobriefing.com/jupiter-weekly-solana-perps-volume-record/ | secondary | — |
| **Pacifica** | perp DEX reported to have passed Jupiter by volume in some periods (~$257B cumulative cited); beta with deposit limits | https://cryptorank.io/news/feed/be0df-pacifica-takes-the-top-spot-on-solana | secondary | — |
| **Drift** | perps up to 101x on flagship markets; ~$155B cumulative cited; reported hack | https://solanacompass.com/news/solana-perp-platforms-cross-108-trillion-in-cumulative-volume-second-globally | secondary | — |

Context (secondary): Solana is cited as the #2 on-chain perps ecosystem behind Hyperliquid (DefiLlama via press).

## D. Past Colosseum (Solana) hackathon winners in prediction markets (secondary)

| Event | Project | One-line | Source |
|---|---|---|---|
| Breakout | **Trepa** (1st, $25k, per search summary) | sentiment prediction mobile app | https://solana.com/news/solana-breakout-winners |
| Breakout | **Melee Markets** (2nd) | "viral market platform blending speculation with prediction markets" | same |
| Cypherpunk | **Capitola** (Consumer 1st) | prediction-markets meta-aggregator | https://blog.colosseum.com/announcing-the-winners-of-the-solana-cypherpunk-hackathon/ |
| Cypherpunk | **Fora** (3rd) | group-chat trading + prediction-market protocol | same |
| Radar | **Fanplay** (4th) | betting / mini-game market on live hamster racing | https://solana.com/news/solana-radar-winners |
| Frontier (2026) | **Bench**, **Mentioned**, **Senthos** (structured products for PMs), Cesto, Clawpump | PM-adjacent winners | https://blog.colosseum.com/announcing-the-winners-of-the-solana-frontier-hackathon/ |

Placings come from search summaries. Verify on the linked pages before citing them in a pitch.

## E. White space (our synthesis for idea-forge; not sourced claims)

1. **A consumer product on the pm-AMM.** The sponsor's own §5 says "What's missing is everything built on top of it", and mainnet has ~13 markets. Any real mainnet usage would be near the top of the pm-AMM's all-time traction.
2. **Resolution and oracles.** pm-AMM has "no oracle, timelock or dispute process". A Pyth/Switchboard-resolved "SOL > $X by date" market factory is suggested by the sponsor and fits the main track's "resolution and oracles".
3. **Markets where people already are** (main track: "Consumer: markets inside the apps people already use"): Telegram, X, wallet (Solflare is a judge), with the Bet Vault ("bets between friends or 1v1").
4. **Random-walk markets** (live sports scores, vote margins, price-vs-strike): the docs say this is exactly where the pm-AMM beats LMSR and constant-product AMMs. That is ammunition for "Why the pm-AMM".
5. **Perps × prediction:** hedging or expressing price views with short-dated binary markets next to perps (Phoenix is a judge). Unexplored here; flag for idea-forge.
