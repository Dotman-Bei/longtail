# Sponsor: Spark / $PREDICT: "Best use of the pm-AMM by PREDICT" (DEEP)

Primary sources, all read 2026-12-03:
- Bounty brief (event page, Chrome): https://hackathons.solana.com/hackathons/perps-and-prediction-markets
- Protocol site (Chrome): https://predict-pm-amm.dev/
- Agent kit (curl): https://predict-pm-amm.dev/hackathon.md · SDK reference https://predict-pm-amm.dev/llms.txt · burner kit https://predict-pm-amm.dev/burner/README.md
- Repo (gh api): https://github.com/sparkfun-labs/pm-amm (MIT; created 2026-09-19, last push 2026-10-15, 5 stars, 4 forks, 5 open issues). Files read: `README.md`, `MAINNET.md`, `HACKATHON.md`, `doc/api-reference.md`
- npm (`npm view`): `@pm-amm/sdk` latest **0.2.0** (modified 2026-09-24)
- Funding proposal (Chrome): https://metadao.fi/decisions/predict-002 · Spark (Chrome): https://justspark.fun/
- On-chain (JSON-RPC to public mainnet + devnet endpoints, 2026-12-03 ~17:15 UTC)

## 1. What they reward (bounty brief, verbatim)

> "Build a product that uses the $PREDICT pm-AMM as a core part of how it works. The pm-AMM is an automated market maker built for outcome tokens on Solana."

**Eligibility**
> "The pm-AMM must be a core part of the product, not a side feature or a mock.
> Working code with a public repo and a short demo."

**Judging criteria** (the brief gives order and a "biggest weight" note, no numbers):
> 1. "**Traction (biggest weight):** how many users did you actually bring? We judge real, on-chain results, not plans or projections: number of users, trades, volume, and fees generated on the pm-AMM. Show us the numbers."
> 2. "**Why the pm-AMM:** show you understand the tech (docs). Explain why the pm-AMM works better for your product than other options (order book, LMSR, constant-product AMM, parimutuel…) and what it makes possible that they don't."
> 3. "**Narrative:** why does this product matter, why now, and why will people care? A clear, compelling story that can attract users and backers."
> 4. "**Depth of pm-AMM integration:** how central and well-built the integration is."
> 5. "**Product today:** what works right now. A hackathon build doesn't need to be perfect, but it should work end to end."
> 6. "**Standalone potential:** could this become a real project after the hackathon?"

**Prize**
> "If awarded, the prize is a $1,000 investment in the winning project (not a grant), plus support from the Spark team to raise up to $25,000 on Backable."
> "If no submission meets the eligibility bar, no winner will be selected."
> "Funded by the $PREDICT treasury via futarchy proposal #002."

**Contacts (from the brief):** pm-AMM predict-pm-amm.dev · X @Predict_PM_AMM · "Telegram (questions & support): t.me/sparkdotfun/4496" · Spark: justspark.fun · @JustSparkIdeas. The kit names **@mathis_btc** on Telegram for SDK and devnet help. Spark's site says founders apply "by reaching @Mathis_btc on Telegram".

**Futarchy proposal PREDICT-002** (metadao.fi, created 2026-09-25, **Passed**, "Final TWAP +13.2%", "$100 volume"): "$1,000 USDC, one time" from the $PREDICT treasury, "approximately 10% of the current treasury allocation". Bounty treasury wallet `9eVXAQRWUGarQqkCDyTg3YqPgrp7GCgwaH3kgfK7UBhs`. The proposal's older judging list (depth / product quality / standalone) and its "Futard.io" raise venue were superseded by the brief (see `event.md` §Cross-source conflicts). The proposal also says Spark "would prefer to select the winner jointly with a decision market, allowing $PREDICT holders to weigh in", **if the hackathon rules allow it**.

**Who Spark is (justspark.fun):** "The market-aligned launchpad for ideas". It raises "8 months of runway on Backable" with "a checkup after 3 months". $PREDICT is listed as "Idea #9 · BUILDERS WANTED · $PREDICT - AMM Prediction Market", raised "$9K" from 49 investors (ticker "1,630.2% · $163,023/$10,000" committed against a $10,000 cap). **Implication:** Spark wants a builder to take the protocol forward ("Predict succeeds when other people ship products on it, and when one of them takes the lead on the protocol", predict-pm-amm.dev §6). Standalone potential and narrative are aimed at that.

## 2. Protocol overview

- **What it is:** an Anchor program implementing Paradigm's pm-AMM (Moallemi & Robinson, Nov 2024, https://www.paradigm.xyz/writing/pm-amm). It is a uniform-LVR AMM for outcome tokens under a Gaussian score model. Price of YES: `P = Φ((y−x)/L)`. Pool value `V(P) = L·φ(Φ⁻¹(P))`: liquidity concentrates around 50% and is withdrawn at the extremes. **Dynamic** variant: `L_t = L_0·√(T−t)`, so expected LVR is constant over the market's life and "LPs end with half of their initial wealth in expectation, rather than losing it all". The withdrawn liquidity is released to LPs continuously (`dC_t` accrual).
- **Best fit per the docs:** "optimal for markets that behave like a random walk (a basketball score, a vote margin), and less so for one-off surprises such as an earthquake happening before a date". This is ammunition for the "Why the pm-AMM" criterion.
- **Deployed (verbatim, predict-pm-amm.dev §3):** "One Anchor program, 34 instructions, with USDC as collateral. The same program ID runs on devnet (for testing) and on mainnet." 266 tests (Rust unit, TS integration, Python reference oracle).
- **Five market types:** Binary (seeded at 50%) · Binary custom seed (1%–99%) · Multi-outcome (2–32 legs, each a binary market) · Commitment vault (crowd commits USDC; launches at target; committers become LPs) · Multi-outcome vault (2–8 legs). **Plus Bet Vault v2** (8 instructions, Sprint 25): "bets between friends or 1v1: stakes set the odds, winner takes the pot, part of the pot becomes an AMM others can trade (optional allowlist of up to 8 keys)".
- **Instruction count:** the api-reference says "26 + 8 bet vault" = 34. Binary 10, group 5, vault 5, vault-group 6, bet vault 8.

## 3. Addresses per network (the architect's feasibility fuel)

| | Devnet | Mainnet-beta |
|---|---|---|
| Program ID | `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` | `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` (same id) |
| Program on-chain? | **yes**: `executable: true`, owner `BPFLoaderUpgradeab1e…` (RPC, 2026-12-03) | **yes**: `executable: true`, owner `BPFLoaderUpgradeab1e…` (RPC, 2026-12-03); MAINNET.md: "✅ Current mainnet deployment (LIVE)" |
| Collateral mint | mock USDC `mUSDC` `3WQ8hCqTNwjrh8WzE2XyoZoUrd1miPcwWfMkmFPUMEWZ` (6 dp) | real USDC `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (6 dp) |
| Protocol DAO (50% of fee) | `4qXyczAr5DuBVaHUwmZT5Xt6hgQ6RwqBYcFGtrv8QEph` (SDK const `PROTOCOL_DAO`) | same; "since the Sprint 25 upgrade; was `HKLj…3ZeL`" |
| Upgrade authority | (not stated) | `2TBg1fasPKnBczbtJpvD6LmEUxNnCoigTDQHB3VnUpv7` (single key) |
| Faucet | `POST https://pm-amm-devnet.vercel.app/api/faucet` `{"wallet":"<pubkey>"}` → 1,000 mUSDC (+ devnet SOL drip during events), 1 claim / wallet / hour, `429` + Retry-After | none: "the faucet is hard-disabled on mainnet … API returns 503" |
| Reference app | https://pm-amm-devnet.vercel.app (market page `/market/<marketId>`, numeric id); visual docs `/docs` | **no public mainnet front-end found** (gap) |
| RPC | `https://api.devnet.solana.com` (rate-limited) | MAINNET.md: "Use a DEDICATED RPC" |

**Mainnet upgrade log (MAINNET.md):** 2026-09-23 Sprint 25 (bet vault v2, swap creator-fee fix, new DAO); 2026-10-15 vault launch-authority fix (`market.authority = vault.authority`). Both builds are noted "identical to devnet".

## 4. Live markets, volume and users today (measured 2026-12-03, ~17:15 UTC)

Measured with read-only JSON-RPC; Market accounts filtered on `dataSize: 443` (the kit says "443 = current account size").

| | Mainnet | Devnet |
|---|---|---|
| Program accounts (all types) | **27** | 9,502 |
| Market accounts (443-byte layout) | **13** | 4,917 |
| Program signatures | **147 total** (oldest 2026-06-04, newest 2026-12-03 15:03 UTC) | ≥1,000 in the latest ~2.5 h alone (14:39 → 17:12 UTC 2026-12-03) |

**Mainnet market names** (decoded ASCII from account data): "Test 1" … "Test 6", "Will everything work without problem ??", "Will Predict be hacked by the end of June", "Can we reach 100 YouTube subscribers in the next 72 hours?", "Will France Score First ?", "Will SOL close above $70 on Dec 3, 2026?", "SOL +5% by Dec 4 16:00 UTC", "SOL −5% by Dec 4 16:00 UTC".

**Reading (ours, not the sponsor's):** mainnet traction is near zero (~150 transactions ever), though someone created live SOL-price markets in the last day. Devnet is crowded with hackathon traffic: the kit said devnet held "~46 expired test markets", and there are now ~4,900. Volume and fees in USDC were **not** computed (it would need transaction parsing); that is a gap. No public dashboard of volume or users was found.

## 5. SDK + entry points

```
pnpm add @pm-amm/sdk @solana/web3.js @anchor-lang/core @solana/spl-token
```
Peer deps (single copy each): `@solana/web3.js@^1.98`, `@anchor-lang/core@^1.0`, `@solana/spl-token@^0.4`.

**Client:**
```ts
new PmAmmClient(cfg: { connection; programId; collateralMint; metaplexProgramId?; provider?; commitment? })
PmAmmClient.readOnly(connection, programId, collateralMint, opts?)
PmAmmClient.fromProvider(provider, programId, collateralMint, opts?)   // enables send.* / flows.*
client.ix.*  (34 raw TransactionInstruction builders, no CU/ATA)
client.send.* (build+sign+send; auto compute-budget + ATAs)
client.flows.* (multi-tx: createGroup, resolveGroup, findClaimableLegs, claimAllGroupWinnings)
client.fetchMarket / fetchAllMarkets(443) / fetchLpPosition / fetchVault / fetchBetVault …
```

**Key send helpers (signatures verbatim from llms.txt):**
```ts
client.send.createMarket(input: { name: string; durationSecs: number; initialPriceBps?: number; depositUsdc?: number }): Promise<{ marketId: number; marketPda: string; signature: string }>
client.send.swap(market, direction: SwapDirection, amountInMicro: number|BN, minOutputMicro: number|BN): Promise<string>
client.send.depositLiquidity(market, amountUsdc: number): Promise<string>
client.send.withdrawLiquidity(market, sharesToBurn: BN|number): Promise<string>
client.send.redeemPair(market, amountMicro: number|BN): Promise<string>
client.send.claimWinnings(market): Promise<string>
client.send.claimLpResiduals(market): Promise<string>
client.send.resolveMarket(market, side: Side): Promise<string>
client.send.createVault(input: { name; commitDurationSecs; marketDurationSecs; minTotalUsdc }): Promise<{ vaultId; vaultPda; signature }>
client.send.vaultCommit(vault, side: Side, amountUsdc: number) / launchVaultMarket(vault) / claimCommitter(vault, market) / refundCommit(vault)
client.send.createBetVault(input: { name; commitDurationSecs; marketDurationSecs; minTotal; lpBps?; resolver?; allowlist?; voidGraceSecs?; collateralMint? })
client.send.betCommit / launchBetVault / resolveBetVault / settleBetVault / voidBetVault / claimBet / refundBet
client.flows.createGroup(input: { name; legNames: string[]; durationSecs; budgetPerLegUsdc }, onProgress?)  // 2..32 legs
```
`Side = "yes" | "no"`. `SwapDirection = "usdcToYes" | "usdcToNo" | "yesToUsdc" | "noToUsdc" | "yesToNo" | "noToYes"`.

**On-chain instruction signatures (api-reference §3, selected):**
```
initialize_market(market_id: u64, end_ts: i64, name: string, initial_price_bps: u16)
deposit_liquidity(amount: u64)
swap(direction: SwapDirection, amount_in: u64, min_output: u64)
withdraw_liquidity(shares_to_burn: u128)
accrue() · claim_lp_residuals() · redeem_pair(amount: u64)
suggest_l_zero(budget_usdc: u64, sigma_bps: u64)       // view-only, emits event
resolve_market(winning_side: Side)                      // authority-only, after end_ts
claim_winnings(amount: u64)                             // amount ignored; settles full balance
initialize_group_market(group_id: u64, end_ts: i64, name: string, leg_count: u8)
initialize_vault(vault_id, name, commit_duration_secs, market_duration_secs, min_total)
```

**PDAs:** Market `["market", market_id_le_u64]` · LpPosition `["lp", market, owner]` · GroupMarket `["group", group_id_le_u64]` · YES/NO mint `["yes_mint"|"no_mint", market]` · Vault `["vault", market]` · CommitmentVault `["vault", vault_id_le_u64]` · CommitPosition `["commit", vault, owner]` (full table in api-reference §1).

**Math (no chain): `@pm-amm/sdk/math`:** `priceFromReserves(x, y, lEff)`, `poolValue`, `estimateSwapOutput` (buys only, ignores the fee), `expectedDailyLvr`, `simulateLpDeposit`, `lpPositionPnl`, group drift helpers.

**Errors/consts:** `mapAnchorError`, `PM_AMM_ERRORS`, `CU = { DEFAULT: 400000, HEAVY: 1400000 }`, `SWAP_FEE_BPS = 200`.

## 6. Integration model: how a third-party product plugs in

- **No Rust needed.** "You don't write Rust: you build an app, a bot or a tool on top of the SDK." A third-party product is a TS client over the one shared program: it creates its own markets (its wallet becomes `market.authority`, which **earns 50% of the 2% fee** and **is the resolver**), or trades and LPs on anyone's markets.
- **Creator economics:** fee "split 50% protocol / 50% market creator". So a product that creates the markets its users trade earns half of all fees. That is a built-in revenue line for "Standalone potential".
- **Signing in Node (CJS):** `PmAmmClient.fromProvider(new AnchorProvider(connection, new Wallet(keypair), { commitment: "confirmed" }), PROGRAM_ID, USDC_MINT)`.
- **Browser:** build the `AnchorProvider` from wallet-adapter; the reference front `app/` (Next.js) does this.
- **Burner wallets (devnet only):** `burner.ts` + `useBurnerWallet()`; each visitor's wallet is auto-funded with "1,000 mUSDC + 0.02 SOL". The key lives in `localStorage`. "For mainnet, use a real wallet (wallet-adapter) or an embedded-wallet provider (e.g. Privy)."
- **Switching cluster:** "Pass the cluster's USDC mint as `collateralMint` to the client; nothing else changes."
- **Resolution:** manual, by the market authority after `endTs`. "There is no oracle." The repo's suggested contributions include oracle adapters (Pyth/Switchboard), dispute windows, an AI or multisig resolver, and a multi-outcome coherence keeper.
- **Zero-to-market quickstart:** `curl -sO https://predict-pm-amm.dev/quickstart/index.cjs` + `package.json`, then `npm install && node index.cjs`. It creates a devnet wallet, uses the faucet, creates a market with 50 mUSDC, buys YES and prints a link. "A full create → trade → resolve → claim cycle takes about 5 minutes."

## 7. Fee model (verbatim)

> "SWAP FEE 2% on the USDC leg · split 50% protocol / 50% market creator · YES↔NO swaps are free"
> "SETTLEMENT 1 winning token = 1 USDC, no fee · YES + NO can always be redeemed 1:1 for USDC"

api-reference: on a BUY the fee is skimmed off the input; on a SELL it is skimmed off the curve output. "The fee does **not** accrue to LPs; their economics remain the curve spread (slippage) + the `dC_t`/LVR dynamics." When the swapper is the creator, `creator_usdc` is omitted. $PREDICT site: "The DAO owns the protocol's share of swap fees: 50% of every fee."

## 8. Working code examples (sources)

- `examples/quickstart-devnet/index.cjs` (also at predict-pm-amm.dev/quickstart/index.cjs): the canonical Node signing client
- `examples/burner-wallet/` (burner.ts, useBurnerWallet.ts, README)
- `examples/helpers/pm-amm-helpers.ts`: `quoteSwap`, `minOutput`, `marketState`, `fetchMarkets`
- `app/`: the Next.js reference front (devnet deployment https://pm-amm-devnet.vercel.app)
- Recipes in llms.txt (read-only list, create + bootstrap, buy YES, crowd vault, custom tx with `ComputeBudgetProgram`)

## 9. Gotchas (verbatim or near-verbatim from the kit, API reference and issues)

- **Same program id on mainnet with real USDC.** "Always pass the devnet mUSDC mint and a devnet RPC. Never paste a mainnet wallet's secret key anywhere."
- **Node ESM:** `@anchor-lang/core` is CJS, so raw-Node ESM import of the SDK fails on `BN`. Use `require()` / `.cjs` or a bundler.
- **Browser `Buffer`:** Vite needs a polyfill in `polyfills.ts`, imported first, then `import("./App")` dynamically. Next.js has one.
- **One copy of `@solana/web3.js`**, or `PublicKey instanceof` breaks.
- **Units:** `send.*` takes human USDC **except** `send.swap` and `send.redeemPair` (raw 6-dp). `ix.*` always takes raw.
- **Quotes:** don't hand-roll them. Stored reserves date from `lastAccrualTs`, and naive quotes "over-promise (+15–80% on a market idle for a day)", so the swap fails with `SlippageExceeded (6007)`. Use `pm-amm-helpers.ts` (`quoteSwap`, 2% fee included). These helpers are slated for **SDK 0.3.0** (open PR/issue #7) and are **not in npm 0.2.0**: copy the file.
- **`ix.swap` needs both YES and NO ATAs**, or you get `AccountNotInitialized (3012)`.
- **Public devnet RPC is rate-limited (429):** batch reads, poll ≥15 s, pause on a hidden tab. `useBurnerWallet({ rpc })` takes your own RPC. Use the Helius/OrbitFlare hackathon RPC.
- **Limits:** market duration ≥300 s; vault commit window ≥60 s; min commit 1 USDC; names 1..64 bytes; `initialPriceBps` 100..9900; group legs 2..32; vault-group legs 2..8.
- **Listing:** `fetchAllMarkets(443)`. Devnet now holds thousands of markets (4,917 measured), so filter on `endTs` / `resolved` and avoid unfiltered `getProgramAccounts` on public RPC.
- **Open issue #12:** "deposit_liquidity exceeds the 1.4M compute-unit limit for pools far from 50% (25 of 400 devnet pools)". Avoid deposits into extreme-priced pools, or seed near 50%.
- **Open issue #11:** "start the accrual clock when the first deposit bootstraps a pool" (unmerged fix).
- **Mainnet SDK staleness:** MAINNET.md: "every client must pass the NEW DAO's ATA … (`@pm-amm/sdk` from this repo does; npm `0.1.0` is stale)". npm latest is 0.2.0 (published 2026-09-24, the day after the Sprint 25 upgrade). **Verify that 0.2.0 derives the new DAO** before any mainnet swap (not verified here: the tarball was not downloaded).
- **Market creation costs** ~0.04–0.05 SOL rent (devnet kit). Create from the builder wallet, not users' burners.
- **Known trust limits (mainnet):** centralized resolution, a single-key upgrade authority, no third-party audit, multi-outcome Σp=1 drift. "Predict on mainnet is a trust-based proof of concept holding real money."

## 10. Open questions (ask on t.me/sparkdotfun/4496 or @mathis_btc; NOT answered by any source)

1. **Does devnet activity count as "Traction"?** The brief says "real, on-chain results … volume, and fees generated on the pm-AMM", while the kit and burner flow are devnet-only. Mainnet traction needs real USDC (a human-only spend).
2. Will the winner be picked by the Spark team, or jointly with a $PREDICT decision market (PREDICT-002 floated the latter)?
3. Is there a public mainnet front-end or indexer for volume and user stats? (None found.)
4. Does npm `@pm-amm/sdk@0.2.0` carry the post-Sprint-25 DAO address and the creator-fee fix?

## 11. Gaps

- The Telegram thread t.me/sparkdotfun/4496 sits in a group and its message didn't render to curl's widget fetch; not read.
- X @Predict_PM_AMM and @JustSparkIdeas were not read (X is login-walled).
- No USDC volume or fee totals were computed for either cluster.
