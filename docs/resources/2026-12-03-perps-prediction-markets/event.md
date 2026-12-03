# Event: Perps and Prediction Markets (Solana Foundation)

- **Source:** https://hackathons.solana.com/hackathons/perps-and-prediction-markets (primary; Chrome-rendered, the bounty `<details>` cards expanded, read 2026-12-03)
- Everything in quotation marks or blockquotes is verbatim from that page unless another source is named.

## Deadline

> "Submissions close: Tuesday 8 December, 4:00pm ET"
> "Judging: through 15 December. Winners announced here."

The header widget says "Submissions close **Dec 8, 2026** · in 5 days" (read 2026-12-03).

- **Absolute:** Tue **2026-12-08 16:00 EST (UTC−5)** = **21:00 UTC** = **22:00 WAT (UTC+1)**. US daylight saving ended 2026-11-01, so ET means EST (UTC−5) on Dec 8. The page has no machine-readable `<time>` element (checked), so this conversion is ours. It matches the guide's earlier live read.
- > "Edits are allowed until submissions close"

## Tagline and size (live counters, 2026-12-03)

> "Long the future. $50K in prizes. One week to build perpetuals and prediction markets on Solana."

Prize pool "$51,000 · $50,000 main track + $1,000 bounties" · Registered **1,412** · Submissions **99** (the guide read 1,411 / 98 earlier the same day).

## Prize structure

**Main track:** "PRIZE POOL $50,000. Awarded by the Solana Foundation, judged across every submission."

| Place | Prize |
|---|---|
| 1st Place | $9,900 |
| 2nd Place | $9,000 |
| 3rd Place | $8,500 |
| 4th Place | $8,000 |
| 5th Place | $7,500 |
| 6th Place | $7,100 |

**Sponsor bounties** (details in `tracks.md`):
- "Best use of the pm-AMM by PREDICT · Spark · $1,000 · FUNDED"
- "Free RPC for All Hackathon Participants · OrbitFlare · Free RPC · FUNDED"
- "Free Helius RPC for All Hackathon Participants · Helius · 1 month of Helius Developer plan · FUNDED"

> "The $50,000 main track prize pool is awarded by the Solana Foundation. Sponsor bounties are judged and paid by each sponsor; see each bounty for its brief. Winners are contacted through the site about payout."

## Judging criteria (main track), verbatim

> "**Judging**
> One question: could this be a real product that people will actually use? Judges look for a real user and problem, a working end-to-end demo, a reason it belongs on Solana, and quality of execution. If you're extending an existing project, judges score what you built during the hackathon, so make it clear what's new."

- **Weights: none are published.** The page lists four things judges look for (real user and problem · working end-to-end demo · a reason it belongs on Solana · quality of execution) with no numbers or order of weight. Do not invent weights; treat them as equal unless a source says otherwise.
- **Judges.** The "Partners" section shows three logo tiles, each captioned "Judging the main track", with image alt text **World**, **Phoenix**, **Solflare**, linking to https://world.xyz/, https://phoenix.trade/ and https://solflare.com/. The launch post adds "and more". No individual judge names are published (gap). What each judge runs (read 2026-12-03):
  - **Phoenix**: "Phoenix: Trade Crypto, Stock & Pre-IPO Perps on Solana" (phoenix.trade, Chrome). A perps exchange with an order book, up to 25x on SOL, a 0.035% fee shown, and equity perps (CRWD, PANW, NET…). SOL-PERP 24h volume read: $14,928,443, OI $2,401,528. A perps-native judge.
  - **World**: page title "world", meta description "World - Trade Everything" (world.xyz, curl). Its product was not explored further (gap).
  - **Solflare**: "Solflare is the best Solana wallet for self-custody. Safely trade, stake, and hold your crypto and NFTs via browser extension and mobile app." (curl). A wallet judge, which plays to consumer and "markets inside the apps people already use".

## What to build (verbatim)

> "Perpetuals and prediction markets already trade on Solana. Build what makes them better, easier or more useful:
> - Perpetuals: perp DEXs and order books, margin and risk engines, liquidations and keepers
> - Prediction markets: new market designs, AMMs and market makers, resolution and oracles, tools for creating markets
> - Trading: terminals, aggregators and routers, bots and agents, mobile trading
> - Infrastructure: price feeds, data and analytics, risk dashboards, settlement
> - Consumer: social and copy trading, markets inside the apps people already use
>
> Pick one wedge and make it excellent."

> "**How to win.** Start with the launch video. Build a perpetuals or prediction markets product on Solana that people would actually use. Start something new, or add a feature to a project you already have: judges score what you build during the hackathon."

- "Start with the launch video" links to https://x.com/solana/status/2127781103926952198. Its post text is quoted under Eligibility below. **The video itself was not transcribed** (no captions or transcript are reachable through text extraction; gap).

## Eligibility (verbatim)

> "Individuals and teams, one submission per team. New projects and new features on existing projects are both welcome, as long as the work you submit was built during the hackathon. Open-source components are fine if you say so."

- **"Built during the hackathon":** no start date is printed on the event page. The launch post (https://x.com/solana/status/2127781103926952198, read in Chrome) is timestamped **"4:05 PM · Dec 1, 2026"** (shown in the browser's local time) and says: "The Solana perps and prediction markets hackathon is now live. With participation and judging from @PhoenixTrade, @world_xyz, @solflare, and more. Time to start building." So the build window is about **Dec 1 → Dec 8, 2026** ("One week"). Work committed before Dec 1 would count as an "existing project"; say what is new.

## Submission format (verbatim)

> "**Submitting**
> - Register, then Submit Project before the deadline
> - Include at least one link: GitHub, live demo, or video
> - Invite teammates from the submit form
> - Edits are allowed until submissions close
> - Building on an existing project? Say in your description what you added during the hackathon"

- The submit form itself (`/hackathons/perps-and-prediction-markets/submit`) was **not opened** (extraction only, no forms). Its exact fields are a gap for Step 3.
- The page shows the user's state as "Registered" (button label).

## Testnet vs mainnet

- **Main track:** the page has no rule either way. It asks for "a working end-to-end demo" and "a real product that people will actually use".
- **pm-AMM bounty:** the brief judges "real, on-chain results … number of users, trades, volume, and fees generated on the pm-AMM" (Traction, the biggest weight). The pm-AMM hackathon kit (predict-pm-amm.dev/hackathon.md) targets **devnet**. Whether devnet activity counts as traction is **not stated** (open question). See `sponsors/spark-predict-pm-amm.md` §Open questions.

## Resources named on the page

> "Solana Playground: write, build and deploy Solana programs in your browser, with an AI assistant built in. No setup needed." (https://playground.solana.com/)

Other links on the page: https://hackathons.solana.com/how-it-works · Leaderboard https://hackathons.solana.com/leaderboard · Showcase https://hackathons.solana.com/showcase.

## Cross-source conflicts

| Fact | Event page (authoritative) | Other source | Note |
|---|---|---|---|
| Total prizes | "$50K in prizes" / "$51,000" | MetaDAO PREDICT-002 (2026-09-25): "featuring $100K in prizes" | The proposal predates the final page; trust the page |
| pm-AMM bounty judging | Traction (biggest) · Why the pm-AMM · Narrative · Depth · Product today · Standalone potential | PREDICT-002: "Depth of pm-AMM integration · Product quality · Potential to become a standalone project" | The page's brief is the published one; the proposal is older |
| pm-AMM bounty raise venue | "raise up to $25,000 on Backable" | PREDICT-002: "on Futard.io" | Spark's own site describes Backable as "the MetaDAO launchpad" |
| pm-AMM judging style | the brief's six criteria | predict-pm-amm.dev/hackathon.md §8: "Judging: at the jury's discretion … a real, usable application and an interesting use case" | The kit's §8 reads generic (it says "ask the organisers in the room"); follow the bounty brief |
