# Idea Forge Brief: Longtail, rolling up-or-down markets for the long tail of Solana tokens, on the $PREDICT pm-AMM

> "Longtail" is a working title; the builder may rename it. This brief is the single source of truth
> handed to the architect (Step 1). It is a brief, not a spec: it fixes *what* and *why*, not *how*.

## Event + constraints

- **Written:** 2026-12-03 by idea-forge (Step 0), `claude-opus-5-5`, effort max.
- **Hackathon:** Perps and Prediction Markets (Solana Foundation):
  https://hackathons.solana.com/hackathons/perps-and-prediction-markets. Resource pack:
  `docs/resources/2026-12-03-perps-prediction-markets/` (read `INDEX.md` first; its ten facts bind).
- **Hard deadline (a calendar fact; idea-forge did not gate on it, and the builder makes the calendar-fit
  call):** Tue **2026-12-08 16:00 EST = 21:00 UTC = 22:00 WAT**. Edits are allowed until then; judging runs
  through 2026-12-15. Work must be built during the hackathon (window about Dec 1 to Dec 8). No product
  code exists yet; the repo holds only docs (pack, tollgate, runsheet, this brief) and a stub README.
- **Team:** solo + AI (autonomous agent pool: architect → executor pool → reviewer).
- **Target tracks:** (1) Spark / $PREDICT **"Best use of the pm-AMM"** bounty (primary); (2) the Solana
  Foundation **main track** ($50,000, six ranked prizes), with the same build.
- **Risk posture:** `safe-feasible`. SDK-only over the already-deployed pm-AMM program (no custom on-chain
  program, no Rust); TypeScript throughout.
- **Network posture:** devnet today; mainnet by configuration only (collateral mint + RPC + wallet mode).
  Any mainnet USDC is the builder's own, human-only spend. Whether devnet activity counts as the bounty's
  Traction is **unanswered** (pack open question 1; the builder is asking Spark in parallel), so the
  product must produce honest, verifiable numbers on either cluster.

## Problem

Short-window up-or-down markets became 2026's breakout prediction product: 5- and 15-minute up/down
markets are about three quarters of Polymarket's crypto volume (Messari/Blockworks), and over 80% when all
fast windows are counted (Dune). Those figures come from secondary search summaries and are unverified.
But these markets exist only for a handful of majors. Jupiter Predict's Degen tab lists **BTC, SOL, ETH,
XRP, BNB, DOGE and HYPE**, sourced mainly from Polymarket's off-chain order book (docs.jup.ag, read
2026-12-03). An order book only exists where a market maker quotes it, and none of the fast venues found
lists Solana-native tokens such as **JUP, JTO, PYTH, BONK or WIF**. Someone trading or holding them has no
capped-risk, no-liquidation way to take or hedge a view on the next hour.

## Solution (one line)

Rolling up-or-down markets for the long tail of Solana tokens, built on the $PREDICT pm-AMM: the house
opens each round at fair odds and keeps them tracking the live price, traders buy or cash out in one tap,
and every round settles from a published price.

## Must-have demo features (the minimum that makes the money shot land)

1. **Round engine (the house: a long-running TypeScript process).** For each listed token and each round
   window it does five things:
   - creates a pm-AMM binary market ("will <TOKEN> close the round at or above its open price?");
   - seeds it with house liquidity at 50%, since an up/down round starts at even odds;
   - keeps the pool near the fair up-probability as the live price moves (house re-pricing);
   - after `endTs`, resolves the market as its authority from the published price, recording the
     evidence (source, slot or publish time, open and close price);
   - recovers the house liquidity for the next round.

   The house wallet is `market.authority`, so it is the resolver and earns the creator half of the fee.
   **This is the longest pole.**
2. **Trade app (web, mobile-first).** A board of live rounds per token, each showing a countdown, a live
   price chart and the pool's on-chain odds.
   - One tap buys **Up** or **Down**.
   - **Cash out** sells the position back to the pool any time before the bell.
   - **Claim** collects winnings after settlement.
   - Wallets: an instant **guest wallet** on devnet (the pm-AMM burner kit, auto-funded), or
     Phantom / Solflare through the wallet adapter on either cluster.
   - Cluster, collateral mint and RPC come from configuration.
3. **Proof page + leaderboard (the "show us the numbers" surface).** Public numbers derived from the
   chain for the app's own markets:
   - unique trader wallets, with house and keeper wallets excluded;
   - trades, volume, and fees generated (creator half and protocol half);
   - each broken down per token, per day and per cluster, every figure linked to Solscan;
   - a trader leaderboard.

   House re-pricing activity is reported on its own line and never counted as users.

## Target sponsor track(s)

- **Spark / $PREDICT "Best use of the pm-AMM"** (primary). The pm-AMM is the whole product. Every round
  is a pm-AMM market the app creates, seeds, re-prices, resolves and recycles. Every user action is a
  pm-AMM swap or claim. Coverage of the six criteria:
  - **Traction:** the proof page, zero-friction guest wallets, and rounds that are always open.
  - **Why the pm-AMM:** see the section below.
  - **Narrative:** every Solana token gets a market.
  - **Depth:** create, seed, swaps in all directions, resolve, claim, LP recovery, and the math
    helpers.
  - **Product today:** end to end on devnet.
  - **Standalone potential:** the house earns 1% of user volume as market creator; letting token
    communities seed their own token's rounds is a post-hackathon path.
- **Main track (Solana Foundation).** It fits two categories: "Prediction markets: new market designs,
  AMMs and market makers, resolution and oracles, tools for creating markets" and "Consumer".
  - **Real user and problem:** traders and holders of long-tail Solana tokens.
  - **Reason it belongs on Solana:** the tokens, their prices, the liquidity, the trades and the
    settlement all live on Solana, and sub-cent fees make $1–$5 positions and hourly rounds viable.

## Judging criteria (published)

- **Main track** (verbatim; **no weights published**, so treat them as equal): "One question: could this be a
  real product that people will actually use? Judges look for a real user and problem, a working end-to-end
  demo, a reason it belongs on Solana, and quality of execution. If you're extending an existing project,
  judges score what you built during the hackathon, so make it clear what's new." Judges: World, Phoenix,
  Solflare "and more". The same organiser's previous winners (Stocklana) were concrete products, many
  "live on mainnet".
- **pm-AMM bounty** (verbatim order; only #1 carries a stated weight):
  1. "**Traction (biggest weight):** how many users did you actually bring? We judge real, on-chain
     results, not plans or projections: number of users, trades, volume, and fees generated on the pm-AMM.
     Show us the numbers."
  2. "**Why the pm-AMM:** show you understand the tech (docs). Explain why the pm-AMM works better for your
     product than other options (order book, LMSR, constant-product AMM, parimutuel…) and what it makes
     possible that they don't."
  3. "**Narrative:** why does this product matter, why now, and why will people care?"
  4. "**Depth of pm-AMM integration:** how central and well-built the integration is."
  5. "**Product today:** what works right now. A hackathon build doesn't need to be perfect, but it should
     work end to end."
  6. "**Standalone potential:** could this become a real project after the hackathon?"

  **Eligibility:** "The pm-AMM must be a core part of the product, not a side feature or a mock. Working
  code with a public repo and a short demo." "If no submission meets the eligibility bar, no winner will be
  selected."

## Why it wins

**White space.** Jupiter Predict's Degen markets cover seven majors, sourced mainly from Polymarket's
off-chain order book. The pack's other Solana prediction apps are order-book or parimutuel ("none found on
an LVR-aware AMM"). Longtail lists fast markets on tokens nobody quotes, with liquidity, trading and
settlement all on Solana through the pm-AMM. It also fills the sponsor's own gap: no consumer product on
top of the pm-AMM, and 13 mainnet markets with about 147 transactions ever.

**Head-to-head vs Jupiter Predict, the strongest incumbent:**

| Criterion | Verdict | Reason |
|---|---|---|
| A real user and problem | **win** | A JUP, JTO or BONK trader gets no fast market there; Longtail opens one every round |
| A reason it belongs on Solana | **win** | Jupiter's fast markets trade against Polymarket's off-chain order book; Longtail's tokens, money-shot prices (Pyth push accounts), liquidity and settlement are all on Solana |
| A working end-to-end demo | **tie** | Both are real and on-chain; ours runs on devnet unless the builder funds mainnet |

It does not compete with Jupiter on the majors. For the bounty, it answers "Why the pm-AMM" with the
docs' own best case: a price-versus-time random walk, served where no order book exists.

## Why the pm-AMM (bounty criterion 2; facts from the pack)

- The docs call it "optimal for markets that behave like a random walk (a basketball score, a vote margin),
  and less so for one-off surprises." "Up or down at the bell" on a token price is that random walk.
- Dynamic variant: "`L_t = L_0·√(T−t)`, so expected LVR is constant over the market's life and LPs end with
  half of their initial wealth in expectation, rather than losing it all." Liquidity thins as the bell
  nears, exactly as a binary's sensitivity grows. So the house's cost of opening a round is bounded and
  known up front, and that is what makes listing thin tokens affordable.
- Against the alternatives:
  - An order book needs a market maker, which the long tail lacks.
  - A constant-product pool's LP is wiped out at resolution.
  - LMSR needs a subsidy and has no time decay.
  - Parimutuel gives no price at entry and no cash-out.
- Creator economics: "SWAP FEE 2% on the USDC leg · split 50% protocol / 50% market creator · YES↔NO swaps
  are free". So the house earns 1% of user volume, and its re-pricing can use the free YES↔NO swaps.

## Demo money shot (~15 seconds)

On a phone, the JUP round shows 40 minutes left. JUP dips on the live chart, and the Up/Down odds slide
on-chain by themselves, because the house keeps them at fair value. One tap buys **Down** for 5 USDC from
a guest wallet. A minute later the card reads **Cash out 6.10**; one tap and the USDC is back, with a
Solscan link. Cut to the bell: the round settles from the published price, winners claim, and the next
JUP round opens at 50%.

## Out of scope (explicit)

- No custom on-chain program (no Rust or Anchor): SDK-only over the deployed pm-AMM.
- No order book, perps engine, margin, leverage or liquidations.
- No user-created markets or permissionless token listing in this build. The token list is
  configuration; "list your token" is post-hackathon.
- No multi-outcome (group) markets, commitment vaults or Bet Vaults.
- No X Blinks (unfurling needs a registry approval) and no Telegram or Discord bot. An optional Telegram
  Mini App entry that just opens the same web app is allowed only if it adds no backend.
- No paid data: no Pyth Hermes subscription and no paid APIs. A Hermes key would be the builder's optional
  spend.
- No AI/LLM features. No KYC, geofencing or compliance features (flagged as post-hackathon work).
- No real-money action by agents. The mainnet flip is configuration the builder applies, and there are no
  guest wallets or faucet on mainnet.
- No standalone indexer service beyond what the proof page needs from the app's own markets. No paid
  incentive programme; any leaderboard prize is the builder's decision outside the build.

## Traction loop (devnet today, mainnet by configuration)

- **Zero friction:** a guest wallet in one tap (burner kit: "1,000 mUSDC + 0.02 SOL" per visitor), or a
  real Phantom / Solflare wallet on devnet. A connected wallet has the same public key on every cluster, so
  judges can check that connected traders are existing Solana wallets.
- **Always something to trade:** rounds run continuously per token, with no market creator needed.
- **Reasons to return and share:** the leaderboard, plus a share card for each settled call
  (should-have).
- **Honest numbers:** the proof page reports users, trades, volume and fees from the chain. It excludes
  house and keeper wallets and splits by cluster. That page is the submission's Traction evidence.
- **Mainnet by configuration:** collateral mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, a mainnet
  RPC, wallet-adapter wallets only, and a sparse cadence with small seeds. First verify the SDK's DAO
  address (pack open question 4). Real USDC is the builder's call. Even a few real users would be a visible
  share of the pm-AMM's all-time mainnet use (13 markets, about 147 transactions, measured 2026-12-03), and
  "live on mainnet" matches what this organiser's last winners advertised.
- Seeding channels and any prizes are the builder's own decisions (human actions), not part of the build.

## Feasibility notes for the architect (primitives, not design)

### pm-AMM: verbatim from the pack (`sponsors/spark-predict-pm-amm.md`, read 2026-12-03)

| | Devnet | Mainnet-beta |
|---|---|---|
| Program ID | `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` (executable, verified via RPC) | same id; MAINNET.md: "✅ Current mainnet deployment (LIVE)" |
| Collateral mint | mock USDC `mUSDC` `3WQ8hCqTNwjrh8WzE2XyoZoUrd1miPcwWfMkmFPUMEWZ` (6 dp) | USDC `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (6 dp) |
| Protocol DAO (50% of fee) | `4qXyczAr5DuBVaHUwmZT5Xt6hgQ6RwqBYcFGtrv8QEph` (SDK const `PROTOCOL_DAO`) | same; "since the Sprint 25 upgrade; was `HKLj…3ZeL`" |
| Upgrade authority | (not stated) | `2TBg1fasPKnBczbtJpvD6LmEUxNnCoigTDQHB3VnUpv7` (single key) |
| Faucet | `POST https://pm-amm-devnet.vercel.app/api/faucet` `{"wallet":"<pubkey>"}` → 1,000 mUSDC (+ devnet SOL drip during events), 1 claim / wallet / hour, `429` + Retry-After | none: "the faucet is hard-disabled on mainnet … API returns 503" |
| Reference app | https://pm-amm-devnet.vercel.app (market page `/market/<marketId>`, visual docs `/docs`) | no public mainnet front-end found |
| RPC | `https://api.devnet.solana.com` (rate-limited) | MAINNET.md: "Use a DEDICATED RPC" |

- "Switching cluster: Pass the cluster's USDC mint as `collateralMint` to the client; nothing else changes."
- **Integration model:** "You don't write Rust: you build an app, a bot or a tool on top of the SDK."
  Repo https://github.com/sparkfun-labs/pm-amm (MIT); full SDK surface https://predict-pm-amm.dev/llms.txt.

**Install + peers**
```
pnpm add @pm-amm/sdk @solana/web3.js @anchor-lang/core @solana/spl-token
```
Peer deps, a single copy of each: `@solana/web3.js@^1.98`, `@anchor-lang/core@^1.0`,
`@solana/spl-token@^0.4`. npm `@pm-amm/sdk` latest is **0.2.0** (2026-09-24).

**Client (verbatim)**
```ts
new PmAmmClient(cfg: { connection; programId; collateralMint; metaplexProgramId?; provider?; commitment? })
PmAmmClient.readOnly(connection, programId, collateralMint, opts?)
PmAmmClient.fromProvider(provider, programId, collateralMint, opts?)   // enables send.* / flows.*
client.ix.*  (34 raw TransactionInstruction builders, no CU/ATA)
client.send.* (build+sign+send; auto compute-budget + ATAs)
client.flows.* (multi-tx: createGroup, resolveGroup, findClaimableLegs, claimAllGroupWinnings)
client.fetchMarket / fetchAllMarkets(443) / fetchLpPosition / fetchVault / fetchBetVault …
```

**`send.*` helpers this product uses (signatures verbatim from llms.txt)**
```ts
client.send.createMarket(input: { name: string; durationSecs: number; initialPriceBps?: number; depositUsdc?: number }): Promise<{ marketId: number; marketPda: string; signature: string }>
client.send.swap(market, direction: SwapDirection, amountInMicro: number|BN, minOutputMicro: number|BN): Promise<string>
client.send.depositLiquidity(market, amountUsdc: number): Promise<string>
client.send.withdrawLiquidity(market, sharesToBurn: BN|number): Promise<string>
client.send.redeemPair(market, amountMicro: number|BN): Promise<string>
client.send.claimWinnings(market): Promise<string>
client.send.claimLpResiduals(market): Promise<string>
client.send.resolveMarket(market, side: Side): Promise<string>
```
`Side = "yes" | "no"`. `SwapDirection = "usdcToYes" | "usdcToNo" | "yesToUsdc" | "noToUsdc" | "yesToNo" | "noToYes"`.

**On-chain instructions (api-reference §3, selected, verbatim)**
```
initialize_market(market_id: u64, end_ts: i64, name: string, initial_price_bps: u16)
deposit_liquidity(amount: u64)
swap(direction: SwapDirection, amount_in: u64, min_output: u64)
withdraw_liquidity(shares_to_burn: u128)
accrue() · claim_lp_residuals() · redeem_pair(amount: u64)
suggest_l_zero(budget_usdc: u64, sigma_bps: u64)       // view-only, emits event
resolve_market(winning_side: Side)                      // authority-only, after end_ts
claim_winnings(amount: u64)                             // amount ignored; settles full balance
```
- **PDAs:** Market `["market", market_id_le_u64]` · LpPosition `["lp", market, owner]` · YES/NO mint
  `["yes_mint"|"no_mint", market]` (full table in api-reference §1).
- **Math (`@pm-amm/sdk/math`, no chain):** `priceFromReserves(x, y, lEff)`, `poolValue`,
  `estimateSwapOutput` (buys only, ignores the fee), `expectedDailyLvr`, `simulateLpDeposit`,
  `lpPositionPnl`.
- **Errors/consts:** `mapAnchorError`, `PM_AMM_ERRORS`, `CU = { DEFAULT: 400000, HEAVY: 1400000 }`,
  `SWAP_FEE_BPS = 200`.
- **Model (YES price):** `P = Φ((y−x)/L)`. Fair value of an up/down round under the same Gaussian model
  (zero drift) is `P(up) = Φ( ln(S_t / S_open) / (σ·√(T−t)) )`. `suggest_l_zero(budget, sigma)` sizes L₀
  from a volatility. *(The formula is ours; the rest is the pack's.)*
- **Signing in Node (CJS):** `PmAmmClient.fromProvider(new AnchorProvider(connection, new Wallet(keypair), { commitment: "confirmed" }), PROGRAM_ID, USDC_MINT)`.
- **Browser:** build the `AnchorProvider` from wallet-adapter; the reference front `app/` (Next.js) does
  this.
- **Burner wallets (devnet only):** `burner.ts` + `useBurnerWallet()`. Each visitor's wallet is
  auto-funded with "1,000 mUSDC + 0.02 SOL"; the key lives in `localStorage`; `useBurnerWallet({ rpc })`
  takes your own RPC. "For mainnet, use a real wallet (wallet-adapter) or an embedded-wallet provider
  (e.g. Privy)."
- **Working code:** `examples/quickstart-devnet/index.cjs` (also https://predict-pm-amm.dev/quickstart/index.cjs:
  "A full create → trade → resolve → claim cycle takes about 5 minutes"), `examples/burner-wallet/`,
  `examples/helpers/pm-amm-helpers.ts` (`quoteSwap`, `minOutput`, `marketState`, `fetchMarkets`), and
  `app/` (the Next.js reference front).
- **Resolution:** "manual, by the market authority after `endTs`. 'There is no oracle.'" The creating
  wallet becomes `market.authority`, "earns 50% of the 2% fee" and "is the resolver".
- **Fees (verbatim):** "SWAP FEE 2% on the USDC leg · split 50% protocol / 50% market creator · YES↔NO
  swaps are free"; "SETTLEMENT 1 winning token = 1 USDC, no fee · YES + NO can always be redeemed 1:1 for
  USDC". On a BUY the fee is skimmed off the input; on a SELL it is skimmed off the curve output. "The fee
  does **not** accrue to LPs; their economics remain the curve spread (slippage) + the `dC_t`/LVR
  dynamics." "When the swapper is the creator, `creator_usdc` is omitted." Unverified, decide at spec
  time: how the house sources YES/NO inventory for fee-free re-pricing (a one-time USDC buy at 2%, or an
  LP withdrawal).

**Traps (verbatim or near-verbatim, pack §9)**
- **Units:** `send.*` takes human USDC **except** `send.swap` and `send.redeemPair`, which take raw 6-dp
  units. `ix.*` always takes raw.
- **Quotes:** don't hand-roll them. Stored reserves date from `lastAccrualTs`, so naive quotes
  "over-promise (+15–80% on a market idle for a day)" and the swap fails with `SlippageExceeded (6007)`.
  Use `pm-amm-helpers.ts` (`quoteSwap`, 2% fee included). The helpers are **not in npm 0.2.0** (slated
  for SDK 0.3.0, open issue/PR #7): **copy the file**.
- **ATAs:** `ix.swap` needs both the YES and NO ATAs, or you get `AccountNotInitialized (3012)`. `send.*`
  creates ATAs automatically.
- **Node ESM:** `@anchor-lang/core` is CJS, so a raw-Node ESM import of the SDK fails on `BN`. Use
  `require()` / `.cjs` or a bundler.
- **Browser `Buffer`:** Vite needs a polyfill in `polyfills.ts`, imported first, then `import("./App")`
  dynamically. Next.js has one built in.
- **One copy of `@solana/web3.js`**, or `PublicKey instanceof` breaks.
- **Public devnet RPC is rate-limited (429):** batch reads, poll every ≥15 s, pause on a hidden tab.
- **Limits:** market duration ≥300 s; names 1..64 bytes; `initialPriceBps` 100..9900.
- **Listing:** `fetchAllMarkets(443)`. Devnet holds about 4,917 markets (measured), so track the app's
  own market ids and avoid unfiltered `getProgramAccounts` on public RPC.
- **Open issue #12:** "deposit_liquidity exceeds the 1.4M compute-unit limit for pools far from 50% (25 of
  400 devnet pools)". Up/down rounds open at 50%, which avoids it; never deposit into an extreme-priced
  pool.
- **Open issue #11:** "start the accrual clock when the first deposit bootstraps a pool" (fix unmerged), so
  seed in the same flow as creation (`createMarket({ …, depositUsdc })`).
- **Mainnet SDK staleness:** "every client must pass the NEW DAO's ATA … (`@pm-amm/sdk` from this repo
  does; npm `0.1.0` is stale)". **Verify that npm 0.2.0 derives `4qXy…QEph` before any mainnet swap**;
  the pack did not verify this.
- **Market creation** costs about 0.04–0.05 SOL rent. "Create from the builder wallet, not users' burners."
- **Mainnet trust limits:** centralized resolution, a single-key upgrade authority, no third-party audit.
  "Predict on mainnet is a trust-based proof of concept holding real money." The pack's warning: "Always
  pass the devnet mUSDC mint and a devnet RPC. Never paste a mainnet wallet's secret key anywhere."
- **Open questions (pack §10, unanswered):**
  1. Does devnet activity count as Traction? (The builder is asking.)
  2. Will Spark pick the winner alone, or jointly with a $PREDICT decision market?
  3. Is there a public mainnet front-end or indexer? None was found, so the proof page computes its own
     numbers.
  4. Does npm 0.2.0 carry the post-Sprint-25 DAO and the creator-fee fix?

  The repo's open issues are #6, #7, #10, #11 and #12; the pack details #7, #11 and #12.

### Price sources: verified in the idea-forge session, 2026-12-03 (NOT in the pack)

- **Pyth Hermes now requires an API key.** Pyth docs: "Since **August 26, 2026**, every
  `hermes.pyth.network` request requires a Pyth API Key"; "Sign up at Pyth Terminal: a free trial is
  included, paid plans cover ongoing use" (docs.pyth.network/pro/pyth-core-upgrade).
  - Tested: `/v2/updates/price/latest` and `/v2/updates/price/{publish_time}` return **HTTP 401** without
    a key, for SOL, JUP, WIF and POPCAT alike.
  - The Terminal Free plan is "15-minute delayed data", with the REST API "Not included"
    (app.pyth.com/products).
  - Feed metadata (`/v2/price_feeds?query=<SYM>&asset_type=crypto`) still answers without a key.
  - So Hermes is an **optional paid upgrade**, not a dependency.
- **Keyless and on-chain: Pyth sponsored push feeds on Solana mainnet.** Pyth: "On Solana, sponsored feeds
  update the push feed accounts". Read them with plain RPC.
  - **Account:** the PDA of seeds `[shard u16 LE = 0, feed_id (32 bytes)]` under the push-oracle program
    `pythWSnswVUd12oZpeFP8e9CVaEqJg25g1Vtc2biRsT`. The account owner is
    `rec5EKMGg6MxZYaMdyBfgwp4d5rB9T1VQH5pJv5LtFJ`.
  - **`PriceUpdateV2` layout:** 8-byte discriminator · 32-byte write authority · verification level (1 byte
    Full / 2 bytes Partial) · feed_id (32) · price i64 · conf u64 · exponent i32 · publish_time i64 ·
    prev_publish_time i64 · ema_price i64 · ema_conf u64 · posted_slot u64.
  - **Freshness:** one mainnet `getMultipleAccountsInfo` at about 17:55 UTC returned these ages:

  | Token | Pyth feed id | Push account (shard 0) | Age at read |
  |---|---|---|---|
  | SOL | `ef0d8b6fda2ceba41da15d4095d1da392a0d2f8ed0c6c7bc0f4cfac8c280b56d` | `7UVimffxr9ow1uXYxsr4LHAcV58mLzhmwaeKvJ1pjLiE` | 34 s (SOL/USD 68.04) |
  | JUP | `0a0408d619e9380abad35060f9192039ed5042fa6f82301d0e48bb52be830996` | `7dbob1psH1iZBS7qPsm3Kwbf5DzSXK8Jyg31CTgTnxH5` | 40 s |
  | PYTH | `0bbf28e9a841a1cc788f6a361b17ca072d0ea3098a1e5df1c3922d06719579ff` | `8vjchtMuJNY4oFQdTi8yCe6mhCaNBFaUbktT482TpLPS` | 5 s |
  | JTO | `b43660a5f790c69354b0729a5ef9d50d68f1df92107540210b9cccba1f947cc2` | `7ajR2zA4MGMMTqRAVjghTKqPPn4kbrj3pYkAVRVwTGzP` | 40 s |
  | W | `eff7446475e218517566ea99e72a4abec2e1bd8498b43b7d8331e29dcb059389` | `BEMsCSQEGi2kwPA4mKnGjxnreijhMki7L4eeb96ypzF9` | about 5.7 h (too slow for rounds) |

  **Stale (sponsorship stopped; do not use):**
  - about 16 days old: BONK (`72b021217ca3fe68922a19aaf990109cb9d84e9ad004b4d2025ad6f529314419`), WIF
    (`4ca4beeca86f0d164160323817a4e42b10010a724c2217c6ee41b54cd4cc61fc`), TRUMP, FARTCOIN, MEW and TNSR;
  - about 107 days old: POPCAT, PENGU, ORCA, GOAT, GRASS and KMNO;
  - months old: RAY, DRIFT, PNUT and ME;
  - no account at all: BOME and MOODENG.

  The sponsored set can change, so check a feed's age before opening a round on it.
- **Keyless, off-chain, any mint: Jupiter Price API v3.** `GET https://lite-api.jup.ag/price/v3?ids=<mint>,<mint>`
  (also `https://api.jup.ag/price/v3`) returned HTTP 200 without a key.
  - Fields returned: `usdPrice`, `blockId` (slot), `liquidity`, `decimals`, `priceChange24h`.
  - Tested mints: BONK `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263` and WIF
    `EKpQGSJtjMFqKZ9KQanSqYXRcF8fBopzLHYxdM65zcjm`.
  - Limits: it gives the latest price only (no price-at-time), its rate limits were not checked, and it is
    a centralized service. That makes it fit for memecoin rounds (a should-have), but **not for the money
    shot**, which runs on a keyless on-chain Pyth feed (JUP, JTO, PYTH or SOL).
- **Settlement norm:** Jupiter's Degen crypto markets "resolve from Chainlink data streams (for example
  the SOL/USD TWAP stream), not from spot markets" (docs.jup.ag). A single-tick close on a thin token is
  manipulable; the incumbent norm is a short averaging window plus visible evidence.
- The pm-AMM reads no oracle. The resolver (the house authority) takes the published price and records it.

### Cost and budget facts

- **Rent per round:** each round is a new market costing about 0.04–0.05 SOL rent (pack). No close
  instruction appears in the pack's instruction summary (verify), so the rent is spent for good.
  - Devnet example: 4 tokens × 24 hourly rounds is about 96 markets a day, or 4–5 devnet SOL a day.
    Cadence and token count are configuration, sized to the devnet SOL the builder can stockpile.
  - Mainnet, at SOL ≈ $68 (Pyth, 2026-12-03), rent is about $3 per round, so mainnet needs a sparse
    cadence.
- **User side:** a first trade in a market creates the YES and NO ATAs, about 0.002 SOL rent each. That
  rent comes back when an empty token account is closed. A burner's 0.02 SOL covers only a few markets,
  so plan to close accounts after cash-out or claim, or to sponsor fees.
- **House liquidity on devnet:** the faucet gives 1,000 mUSDC per wallet per hour. Recover the seed after
  each round with `withdrawLiquidity` and `claimLpResiduals`. Against informed flow, a dynamic-pm-AMM LP
  ends with "half of their initial wealth in expectation"; the house's own re-pricing wins part of that
  back.
- **Numbers:** no public pm-AMM volume or fee indexer exists (a pack gap). Derive the proof page's numbers
  from the transactions of the app's own markets, e.g. `getSignaturesForAddress` per market PDA plus
  decoding. On Helius, `getProgramAccounts` costs 10 credits.

### RPC, hosting, machine

- **RPC:** Helius, 1-month Developer plan (10M credits, 50 rps).
  - Claiming it is a human action: sign up at dashboard.helius.dev, then message Telegram @bradyowen with
    the signup email.
  - Endpoints: `https://devnet.helius-rpc.com/?api-key=…` and `https://mainnet.helius-rpc.com/?api-key=…`.
  - OrbitFlare's free week lapses around Dec 8, so use Helius for anything that must stay up through
    judging.
  - Reading the Pyth push accounts needs a **mainnet** RPC, even while the markets run on devnet.
  - Keys go in env vars only. A `NEXT_PUBLIC_*` RPC URL makes its quota public, so use a proxy or a
    separate front-end key.
- **Hosting:** the round engine is a long-running process. It must run from the first public deploy
  through judging (2026-12-15), so pick a host that allows that (not a daily cron). Past campaigns hosted
  web apps on Vercel.
- **Machine** (tollgate + past campaigns):
  - Windows, Node v22.23.4; WSL has Node v24.22.3. The WSL Solana/Anchor toolchain is present but not
    needed (SDK-only).
  - The workspace path contains a space ("VIBE CODE"), and one prior campaign's Node tooling broke on it.
  - `git push` can stall on the default credential helper; use
    `git -c credential.helper= -c "credential.helper=!gh auth git-credential" push`.
- **Secrets:** env-var names only. Examples: `HOUSE_KEYPAIR_PATH` (the house / market-authority key),
  `HELIUS_RPC_URL`, and an optional `PYTH_API_KEY`. Never a mainnet secret key in the repo.

### Day-1 external dependencies (human actions)

1. **Claim the Helius Developer plan.** This is the one dependency to request on day 1.
2. **Stockpile devnet SOL for market rent** (public faucets, plus the pm-AMM faucet's SOL drip).
3. **Spark's answer on devnet traction** (already asked). It decides whether to fund a mainnet round.
4. **Optional, paid:** a Pyth Terminal key, only if the builder wants signed Hermes prices for every feed.

## Rubric mapping (why this won, for the record)

**Weights.** Adapted to the published criteria, with buildability kept highest and the `safe-feasible`
nudge applied: **Intrinsic buildability 40 · Theme + track fit 25 · Demo WOW + story 20 · Novelty 15.**
Track fit here covers pm-AMM core, Why the pm-AMM, depth, a traction loop that works on devnet now, and a
reason for Solana. Traction is the bounty's biggest weight and "people will actually use it" is the main
track's one question, so 5 points moved from WOW to Fit. `safe-feasible` moved 5 points from Novelty to
buildability.

**Knocked out at the gate (external blockers):**
- markets traded inside X posts (unfurling needs a Blinks registry approval);
- hackathon-outcome markets (they resolve on the judges' decision after the deadline);
- no-loss markets (no devnet yield source);
- flight-delay cover (paid data and live conditions);
- a delta-hedged LP vault (it depends on a third-party perp venue's devnet).

**Scores** (maximum 500): **Longtail 480** (buildability 5, fit 5, WOW 4, novelty 5).

| Runner-up | Score | Why it fell short |
|---|---:|---|
| Swipe-to-predict | 410 → 390 | Head-to-head tie with Trepa, a past hackathon winner |
| Majors-only rounds | 410 → 365 | Loses "a real user" to Jupiter's Degen |
| "Call it" creator calls | 400 | Depends on recruiting creators |
| Staked takes | 400 | A weak fit for the pm-AMM |
| Fair-value radar | 400 → 360 | Its money shot needs other people's mispriced markets |
| Group-chat markets | 370 | Duplicates Fora, a past hackathon winner |

**Pressure test.** The one hidden dependency found was price data, since Hermes has needed a key since
2026-08-26. It is resolved without spend: keyless on-chain Pyth push feeds cover SOL, JUP, PYTH and JTO,
and the keyless Jupiter Price API covers memecoins. The money shot needs neither a key nor a paid plan.
