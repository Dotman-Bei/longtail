# Longtail: design spec

- **Status:** design approved by the builder in the architect dialogue on 2026-12-04 (approach 1; Sections 1–6;
  the gas-drip fallback; the amendments recorded in §2). This file is the single source of truth for *how*;
  the brief (`docs/idea-forge/2026-12-03-longtail-brief.md`) stays the source for *what* and *why*.
- **Written:** 2026-12-04 by the architect (`claude-opus-5-5`, effort xhigh).
- **Inputs:** the brief; the resource pack `docs/resources/2026-12-03-perps-prediction-markets/` (INDEX first);
  the runsheet `docs/guide/2026-12-03-perps-prediction-markets-runsheet.md`; the tollgate report
  `docs/tollgate/2026-12-03-tollgate.md`; the `@pm-amm/sdk@0.2.0` npm tarball; the pm-AMM program source
  (github.com/sparkfun-labs/pm-amm); read-only RPC probes listed in §17.
- **Plans built from this spec:** `docs/superpowers/plans/2026-12-04-longtail-<subsystem>.md`, one per
  subsystem in §14. Each plan's header names this file as its source spec.

## 0. Header (verbatim from the architect kickoff, 2026-12-03)

**FRONTEND SOURCE OF TRUTH (three lines, verbatim):**

> design-taste-frontend (github.com/Leonxlnx/taste-skill, installed at ~/.claude/skills/design-taste-frontend/) is the only source of truth for every product frontend: the landing page at /, the app at /app and any other UI. No other design skill, reference, spec or library default may set or override a visual decision, and the skill is never copied into the project repo.
>
> If the build has any web UI, put these three lines verbatim at the top of the architect and Step 2 orchestrator kickoffs; the architect plans every UI task from the skill, the landing page included.
>
> In Step 2, every UI task's executor reads ~/.claude/skills/design-taste-frontend/SKILL.md in full before writing code (executors have no Skill tool), and the orchestrator accepts a UI task only after the skill's gate (scripts/gate.mjs) and its section 5 checklist pass.

**The one exception to "never copied into the project repo"** (the builder's ruling, 2026-12-04, recorded
here as required): the kit's *runtime* files that the built pages actually load are committed byte-identical
under `apps/web/public/assets/`, with an MIT notice naming the source. Nothing else from the skill enters the
repo: no `SKILL.md`, `references/`, `scripts/`, `library/`, nor any asset a page does not load. The gate always
runs from `~/.claude/skills/design-taste-frontend/`. A check task (`scripts/check-kit-files.mjs`, §9.8) fails
the build if any other skill file appears. This exception covers those loaded runtime files only.

**PROJECT (verbatim):** Rolling up-or-down markets for the long tail of Solana tokens, built on the $PREDICT
pm-AMM: the house opens each round at fair odds and keeps them tracking the live price, traders buy or cash out
in one tap, and every round settles from a published price.

**CONSTRAINTS (verbatim):** Solana devnet first: pm-AMM program GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y,
collateral mUSDC 3WQ8hCqTNwjrh8WzE2XyoZoUrd1miPcwWfMkmFPUMEWZ. Mainnet only by configuration (collateral USDC
EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v + RPC + wallet mode); any real-USDC spend is mine, never an
agent's. TypeScript on Node >=20 (Windows has v22.23.4); a mobile-first React web app; @pm-amm/sdk 0.2.0 with
one copy each of @solana/web3.js ^1.98, @anchor-lang/core ^1.0 and @solana/spl-token ^0.4. SDK-only, no custom
on-chain program. Prices: the money shot uses keyless on-chain Pyth push feeds on Solana mainnet; Pyth Hermes
needs a paid key since 2026-08-26 and is optional (see the brief's feasibility notes). The round engine and app
must be public early (Traction is the bounty's biggest weight) and stay up through judging (2026-12-15). Hard
deadline Tue 2026-12-08 16:00 EST = 21:00 UTC = 22:00 WAT (a calendar fact: idea-forge did not gate on it, and
the calendar-fit call is mine). Team = solo + AI. Target track(s): Spark / $PREDICT "Best use of the pm-AMM"
bounty + Solana Foundation main track. Must land the demo money shot. Out of scope: custom on-chain programs;
order books, perps, margin, leverage, liquidations; user-created markets or permissionless listing; group
markets, commitment vaults, Bet Vaults; X Blinks and Telegram/Discord bots; paid data or paid APIs; AI/LLM
features; KYC/geofencing/compliance; any mainnet spend performed by an agent; a standalone indexer service;
paid incentive programmes.

**SCHEDULE (verbatim):** about 4.5 days remain. Plan the task DAG so the round engine and the one-tap buy /
cash-out / claim path land first and go public on devnet by Dec 5-6, then the proof page, then the landing page
and polish. If scope must be cut, the order is: share card, then leaderboard, then memecoin rounds. Never cut
the engine, the one-tap flow, or the proof-page numbers. Mark the cut-line tasks in the manifest so I can drop
them without re-planning.

**Target / runtime / deadline (confirmed back to the builder at Stage 1):** Solana devnet (mainnet by
configuration only) · TypeScript, Node ≥ 20 (v22.23.4 on the Windows build machine; Node 22 pinned on the VPS),
pnpm 10.33.0 workspace · deadline **2026-12-08 21:00 UTC**, judging through **2026-12-15**.

## 1. What we are building

Three subsystems over the deployed pm-AMM program, no custom program:

1. **The house** (`apps/house`): one long-running Node process on the builder's VPS. It runs the round engine
   (open, seed, re-price, settle, recover), a read API, the `/proof` indexer, a Solana JSON-RPC proxy and the
   devnet gas drip.
2. **The web app** (`apps/web`): a static, mobile-first React SPA on Vercel at `https://longtail.suitz.xyz`,
   with three pages: `/` (landing), `/app` (trade), `/proof` (numbers).
3. **Ops** (`ops/`): the VPS setup, systemd unit, Caddy, deploy-with-rollback, key generation and backup, and
   the runbook. Every step that touches the VPS, a key, funds, DNS or a deploy is the builder's human gate.

Shared pure code lives in `packages/core`.

**Money shot (from the brief):** on a phone, the JUP round shows 40 minutes left. JUP dips on the live chart,
and the Up/Down odds slide on-chain by themselves, because the house keeps them at fair value. One tap buys
**Down** for 5 USDC from a guest wallet. A minute later the card reads **Cash out 6.10**; one tap and the USDC is
back, with a Solscan link. Cut to the bell: the round settles from the published price, winners claim, and the
next JUP round opens at 50%.

## 2. Design decisions

| # | Decision | Source |
|---|---|---|
| D1 | Approach 1: one house service on the VPS (engine + read API + proof indexer module + RPC proxy + drip) and a static SPA on Vercel; `packages/core` shared. The chain is the only source of truth; the house keeps a rebuildable cache. | builder, 2026-12-04 |
| D2 | The engine runs on the builder's existing Ubuntu VPS, not a PaaS: dedicated non-root user `longtail`, systemd (no Docker), `Restart=always`, `MemoryMax=768M`, enabled on boot. Other services on the box are never touched. | builder, 2026-12-04 |
| D3 | Deploys are manual and human-gated: a read-only deploy key and one idempotent `deploy.sh` (fetch, install, build, switch, restart, health check, rollback). The orchestrator never SSHes to the VPS. | builder, 2026-12-04 |
| D4 | Public HTTPS: Caddy on the VPS at `longtail-api.suitz.xyz` → `127.0.0.1:8787`. Fallback if DNS cannot be added: a Cloudflare named tunnel (not planned as tasks). | builder, 2026-12-04 |
| D5 | Secrets live outside the repo in root-owned mode-600 files under `/etc/longtail/`; the service receives keys through systemd `LoadCredential=`. The house key is devnet-only; a mainnet key never goes on this VPS. | builder, 2026-12-04 |
| D6 | Web app at `https://longtail.suitz.xyz` (builder's Vercel project; builder adds the domain). `API_PUBLIC_URL=https://longtail-api.suitz.xyz`; CORS allows the web origin. | builder, 2026-12-04 |
| D7 | Design kit: option A, the one-off exception in §0, enforced by the check task. Every page (`/`, `/app`, `/proof`) passes the full gate on its own. On `/app` the hero is the live round card and the dealt moment is the bell. | builder, 2026-12-04 |
| D8 | Settlement price = the **first** Pyth push update whose `publish_time ≥ bell`. Nobody can know it while trading is open (trading stops on-chain at `end_ts`). | builder approved Section 2, 2026-12-04 |
| D9 | **Up wins if close ≥ open (a tie goes to Up)**, matching the brief's "at or above its open price". The round card and the landing page state the rule in one line: "Up wins if <TOKEN> closes at or above its open price." Config `tieGoesTo: "up"`. | builder, spec approval 2026-12-04 |
| D10 | Close of one round = open of the next: the settling update also opens the series' next round. Each round's evidence is published on-chain in its own transactions (memos). | builder approved Section 2 |
| D11 | Settlement uses Pyth's aggregate price (many publishers, with a confidence interval) from a single update, not a TWAP: the push account holds only the latest update and Hermes (which serves history) needs a paid key. The confidence and EMA price are recorded in the evidence. | derived (brief: settlement norm) |
| D12 | Markets are created from the SDK's instruction builders (exact `end_ts` on the bell), not `send.createMarket` (whose `endTs = now + duration` drifts). | derived (SDK source) |
| D13 | Re-pricing uses fee-free YES↔NO swaps from house inventory. Inventory comes from a 20 % partial LP withdrawal right after open (price-neutral) and from claiming the LP residuals the pool releases as it decays. | builder approved Section 2; resolves the brief's open question |
| D14 | Recovery after resolve = claim LP residuals → redeem pairs → claim winnings → burn losing remainder → close the house's YES/NO token accounts. `withdraw_liquidity` is refused once resolved (`MarketAlreadyResolved`); `resolve_market`'s final accrual releases all remaining reserves to LPs. | derived (program source) |
| D15 | Defaults: 4 series (JUP, SOL, JTO, PYTH), 60-minute rounds, staggered bells (JUP :00, SOL :15, JTO :30, PYTH :45), 250 mUSDC seed. All are configuration. | builder approved Section 2 |
| D16 | Per-token round length, `roundSeconds ≥ 360` (the program's minimum is 300; the extra 60 s absorbs settle-and-open latency); a `jup-demo` series (600 s rounds) exists for recording and is **off by default**. | builder amendment 6 |
| D17 | Floors: below 0.5 SOL or below seed + 250 mUSDC the engine skips opens (one log line per skip); settling and recovery always continue. `/healthz` reports the pause but stays 200. | builder, 2026-12-04 |
| D18 | House mUSDC top-up: the house claims the pm-AMM faucet (1,000 mUSDC) when it holds < 3,000 mUSDC and its last claim was ≥ 61 minutes ago, honouring `Retry-After`. Devnet only. Worst case (50 % of seed lost per round) is 500 mUSDC/hour, half the faucet rate. | builder amendment 1 |
| D19 | The pm-AMM faucet currently gives **0 SOL** (verified §17). Fallback: a separate devnet **gas wallet** drips **0.01 SOL once per wallet** through `POST /v1/drip`, limited to 3 wallets per IP per day and 0.5 SOL per day overall (config). `/healthz` reports when the daily cap is hit. Each drip carries a Memo `LT1 drip guest` or `LT1 drip own`, which is how `/proof` labels guest and own-wallet traders after a rebuild. The gas wallet is never the house key and is excluded from `/proof`. | builder amendment 2 + approval; review fix |
| D20 | Failure isolation: each series' step runs in its own try/catch; a failure is logged and retried next tick with back-off; it never kills the process (the API and proxy share it). | builder amendment 3 |
| D21 | RPC config is an ordered fallback list per cluster (Helius first, public after), with failover on 429 / 5xx / timeout. | builder amendment 4 |
| D22 | Pyth reads are batched (`getMultipleAccounts`); the Helius credit estimate is §12.3. | builder amendment 5 |
| D23 | The read API runs on `node:http` with no web framework; the web app uses React + Vite + React Router and Wallet Standard wallets through `@solana/wallet-adapter-react` (no wallet-adapter UI package, because visuals come only from the design skill). | derived |
| D24 | The house ships as one CommonJS bundle built by tsup (avoids the SDK's ESM `BN` import trap); tests use vitest with the SDK inlined. | derived (SDK tarball) |
| D25 | Executors never broadcast. The first on-chain run is the builder's devnet smoke (human gate H7), executed by `deploy.sh --smoke` from the release directory before the first switch. | builder addition 3 |
| D26 | At H5 the builder makes an encrypted offline backup of the house and gas keys (devnet only); losing the house key strands open rounds. | builder addition 2 |
| D27 | The submission draft states plainly that the repo was created on 2026-12-03 and all work is new in the hackathon window. | builder addition 4 |
| D28 | Cut-line tasks carry a title suffix `(cut line N: <feature>)` and a `cut_line: N` manifest field; no uncut task depends on a cut task. Cut order: 1 share card, 2 leaderboard, 3 memecoin rounds. | builder + kickoff |
| D29 | No agent touches mainnet. The mainnet configuration exists and is checked read-only (DAO address, Pyth reads); running a mainnet engine is the builder's own action elsewhere, with a key that never touches the VPS. | kickoff + builder |

## 3. Architecture

```
            Solana mainnet (read-only)                         Solana devnet
   Pyth push accounts (SOL, JUP, JTO, PYTH)            pm-AMM program GV1F…N16y, mUSDC 3WQ8…MEWZ
                  ▲  getMultipleAccounts                          ▲  create / swap / resolve / claim
                  │                                               │
   ┌──────────────┴───────────────────────────────────────────────┴───────────────┐
   │  VPS · systemd longtail-house.service · user longtail · 127.0.0.1:8787        │
   │  apps/house/dist/house.cjs                                                     │
   │   engine (per-series state machines) · indexer · read API · RPC proxy · drip   │
   │   state: /var/lib/longtail (price points, proof index, drip log)               │
   └──────────────────────────────▲─────────────────────────────────────────────────┘
                                  │ https://longtail-api.suitz.xyz (Caddy, TLS)
   ┌──────────────────────────────┴───────────────┐        pm-AMM faucet (CORS *)
   │ Vercel · https://longtail.suitz.xyz          │──────▶ POST /api/faucet {wallet}
   │ apps/web (static SPA): /  /app  /proof       │
   │ guest burner or Phantom/Solflare signs txs   │
   └──────────────────────────────────────────────┘
```

### 3.1 Repo layout

```
package.json                 # pnpm workspace root; "packageManager": "pnpm@10.33.0"; engines node >=20
pnpm-workspace.yaml          # packages/*, apps/*
tsconfig.base.json           # strict, ESM, NodeNext / Bundler resolution per package
config/devnet.json           # cluster config (§4.1), committed, no secrets
config/mainnet.json          # USDC mint, no series enabled, no drip, no faucet, no guest wallets
packages/core/               # @longtail/core: pure TS, no I/O
apps/house/                  # @longtail/house: Node service, bundled to dist/house.cjs, dist/smoke.cjs, dist/keygen.cjs
apps/web/                    # @longtail/web: Vite + React SPA → dist/
apps/web/public/assets/      # the loaded kit runtime files + LICENSE-taste-skill.txt (§0 exception)
vercel.json                  # Vercel project config at the repo root (install, build, output, rewrites; §9.1)
ops/                         # setup.sh, deploy.sh, backup-key.sh, preflight.sh, longtail-house.service,
                             # Caddyfile, house.env.example, runbook.md, test/ (bash harness)
scripts/check-kit-files.mjs  # the kit-files check task (§9.8)
docs/                        # pack, brief, tollgate, runsheet, this spec, plans, manifest, gates
```

### 3.2 Dependencies

- `@pm-amm/sdk` **0.2.0** exact. Peers, exactly one copy each, enforced by `pnpm.overrides` at the root:
  `@solana/web3.js` ^1.98.4, `@anchor-lang/core` ^1.0.1, `@solana/spl-token` ^0.4.14.
- House: `tsup` (bundle), `vitest`. No HTTP framework (`node:http`).
- Web: `react`, `react-dom`, `react-router`, `vite`, `@vitejs/plugin-react`, `buffer` (polyfill),
  `@solana/wallet-adapter-react`, `@solana/wallet-adapter-base`, `vitest`, `@testing-library/react`, `jsdom`.
  Versions are the latest stable at scaffold time, pinned by the lockfile.
- `pm-amm-helpers.ts` (`quoteSwap`, `minOutput`, `marketState`, `fetchMarkets`) is **copied** from
  `github.com/sparkfun-labs/pm-amm/examples/helpers/` (MIT) into `packages/core/src/vendor/pm-amm-helpers.ts`
  with its licence header; it is not in npm 0.2.0.

## 4. Configuration

### 4.1 Cluster config file (`config/<cluster>.json`, validated by `@longtail/core` `parseClusterConfig`)

| Key | devnet default | Meaning |
|---|---|---|
| `cluster` | `"devnet"` | `"devnet" \| "mainnet"` |
| `programId` | `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` | pm-AMM program |
| `collateralMint` | `3WQ8hCqTNwjrh8WzE2XyoZoUrd1miPcwWfMkmFPUMEWZ` | mUSDC (6 dp); mainnet `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| `protocolDao` | `4qXyczAr5DuBVaHUwmZT5Xt6hgQ6RwqBYcFGtrv8QEph` | must equal the SDK's `PROTOCOL_DAO` (checked at boot) |
| `tokens[]` | SOL, JUP, JTO, PYTH (`source: "pyth-push"`) | `{symbol, source, pythAccount, feedId, sigmaAnnual}`; the Pyth push accounts and feed ids are the values in the brief's *Price sources* table; memecoin tokens use `source: "jupiter"` with `mint` (§6.10) |
| `tokens[].sigmaAnnual` | SOL 0.70 · JUP 1.00 · JTO 1.10 · PYTH 1.10 | per token only (there is no top-level σ); annualised volatility for fair odds |
| `series[]` | `jup-1h` (JUP, 3600 s, offset 0), `sol-1h` (SOL, 3600, 900), `jto-1h` (JTO, 3600, 1800), `pyth-1h` (PYTH, 3600, 2700), `jup-demo` (JUP, 600, 0, **disabled**), `smoke` (JUP, 360, 0, **disabled**; used only by the H7 smoke so reconcile knows its token) | `{id, token, roundSeconds ≥ 360, offsetSeconds, enabled}`; ids match `^[a-z0-9-]{1,12}$`; `parseClusterConfig` rejects `roundSeconds < 360` |
| `featuredSeries` | `"jup-1h"` | the series whose live round `/app` features by default (§9.1) |
| `seedMusdc` | 250 | house deposit per round |
| `inventoryShare` | 0.20 | LP share withdrawn right after open (§6.3) |
| `tickSeconds` | 5 | engine tick |
| `bellPollSeconds` | 1 | Pyth poll cadence from bell − 30 s until settled |
| `repriceBandPp` | 1.5 | re-price when \|pool − fair\| > band (percentage points) |
| `fairClamp` | [0.03, 0.97] | fair odds clamp |
| `repriceStopSeconds` | 10 | stop re-pricing this long before the bell |
| `maxPriceAgeSeconds` | 120 | no open and no re-price on an older price |
| `settleTimeoutSeconds` | 600 | after this long without a qualifying price the series shows `settle-waiting` (it keeps waiting) |
| `tieGoesTo` | `"up"` | D9 |
| `floors` | `{ "sol": 0.5, "musdc": 250 }` | opens need SOL ≥ 0.5 and mUSDC ≥ `seedMusdc` + 250 |
| `faucet` | `{ "enabled": true, "url": "https://pm-amm-devnet.vercel.app/api/faucet", "targetMusdc": 3000, "minIntervalSeconds": 3660 }` | house top-up (D18); `enabled: false` on mainnet |
| `drip` | `{ "enabled": true, "lamports": 10000000, "perIpPerDay": 3, "dailyCapLamports": 500000000 }` | D19; `enabled: false` on mainnet |
| `guestWallets` | `true` | `false` on mainnet |
| `explorer` | `"https://solscan.io"` with `?cluster=devnet` | link builder |

### 4.2 House environment (`/etc/longtail/house.env`, root 600; names only in the repo)

| Name | Example / default | Notes |
|---|---|---|
| `CLUSTER` | `devnet` | selects `config/<cluster>.json` |
| `CONFIG_PATH` | `config/devnet.json` | relative to the release dir |
| `RPC_URLS` | `https://devnet.helius-rpc.com/?api-key=…,https://api.devnet.solana.com` | ordered, comma-separated |
| `PYTH_RPC_URLS` | `https://mainnet.helius-rpc.com/?api-key=…,https://api.mainnet-beta.solana.com` | ordered, mainnet |
| `HOUSE_KEYPAIR_PATH` | set by the unit: `%d/house-key` | systemd credential |
| `GAS_KEYPAIR_PATH` | set by the unit: `%d/gas-key` | systemd credential |
| `API_HOST` / `API_PORT` | `127.0.0.1` / `8787` | loopback only |
| `API_PUBLIC_URL` | `https://longtail-api.suitz.xyz` | |
| `CORS_ORIGINS` | `https://longtail.suitz.xyz` | comma-separated; dev adds `http://localhost:5173` |
| `STATE_DIR` | `/var/lib/longtail` | from `StateDirectory=` |
| `EXCLUDED_WALLETS` | (empty) | extra wallets excluded from `/proof` (e.g. smoke guests) |
| `SERIES_ENABLED` | (empty = config) | comma list overriding `enabled`, e.g. `jup-1h,sol-1h,jto-1h,pyth-1h,jup-demo` |
| `LOG_LEVEL` | `info` | |

### 4.3 Web build environment (Vercel project settings)

`VITE_API_URL=https://longtail-api.suitz.xyz` · `VITE_CLUSTER=devnet`. The web app reads its cluster config
(mint, program, guest wallets, explorer) from the bundled `config/<cluster>.json` and never holds an RPC key:
all RPC goes through `POST /v1/rpc`.

## 5. `packages/core` (pure, unit-tested, no I/O)

| Module | Exports (names fixed; plans paste full signatures) |
|---|---|
| `config.ts` | `parseClusterConfig(json: unknown): ClusterConfig`, types `ClusterConfig`, `TokenConfig`, `SeriesConfig` |
| `fair.ts` | `fairUp(spot: number, open: number, sigmaAnnual: number, secondsToBell: number, clamp: [number, number]): number` = `Φ(ln(spot/open) / (σ·√τ))` clamped, `τ = secondsToBell / 31_536_000`; throws `RangeError` when `secondsToBell ≤ 0` (callers stop re-pricing `repriceStopSeconds` before the bell) |
| `pyth.ts` | `decodePriceUpdateV2(data: Uint8Array): PythPrice` → `{ feedId, price: bigint, conf: bigint, expo: number, publishTime: number, prevPublishTime: number, emaPrice: bigint, emaConf: bigint, postedSlot: bigint, verificationLevel: "full" \| "partial" }`; `priceToDecimalString(price: bigint, expo: number): string` (exact, no float) |
| `schedule.ts` | `MIN_ROUND_SECONDS = 360`, `OPEN_MARGIN_SECONDS = 330`; `nextBell(series: SeriesConfig, nowSec: number): number` (the first bell `offsetSeconds + k·roundSeconds` after `nowSec`, UTC epoch seconds); `nextOpenBell(series: SeriesConfig, nowSec: number): number` (the first bell with `bell − nowSec ≥ MIN_ROUND_SECONDS`) |
| `names.ts` | `encodeRoundName({ seriesId, bellTs, openPrice }): string` → `LT1\|<seriesId>\|<YYYY-MM-DDTHH:MMZ>\|<openPrice>` (≤ 64 bytes, asserted); `decodeRoundName(name: string): RoundName \| null` |
| `memo.ts` | `encodeOpenMemo(e: OpenEvidence): string`, `encodeSettleMemo(e: SettleEvidence): string`, `decodeMemo(text: string)`; compact JSON with `v:1`, ≤ 400 bytes, asserted |
| `pool.ts` | `poolUp(market: MarketSnapshot, nowSec): number` (via the copied helpers' `marketState` + SDK `priceFromReserves`); `repriceSwap(market, target: number, nowSec): { direction: "yesToNo" \| "noToYes"; amountIn: bigint; minOut: bigint } \| null` (§6.4) |
| `quote.ts` | thin wrappers over the copied `quoteSwap` / `minOutput` for buy, cash-out and the house's YES↔NO swaps; `SLIPPAGE_BPS = 100` for users, `50` for the house |
| `classify.ts` | `classifyTx(tx: ParsedTxLike, ctx: ClassifyContext): ClassifiedEvent[]` (§8.2) |
| `errors.ts` | `userMessage(err: unknown): { code: string; text: string }` mapping pm-AMM codes (via SDK `mapAnchorError`) and wallet/token errors to the copy in §9.5 |
| `vendor/pm-amm-helpers.ts` | the copied helpers (MIT header kept) |

## 6. The round engine (`apps/house`)

### 6.1 Ports (interfaces the engine is tested against)

- `ChainPort` (devnet): `getMarkets(pdas)`, `getBalances(owner)`, `findHouseMarkets()` (filtered
  `getProgramAccounts`: memcmp offset 0 = the `Market` account discriminator `[219,190,213,55,0,227,198,154]`,
  memcmp offset 8 = the house public key; `authority` is the account's first field, §17), `send(ixs, label)` returning a
  signature, `simulate(ixs)`, `getSignaturesForAddress(addr, until?)`, `getTransaction(sig)`.
- `PricePort` (mainnet): `readPyth(accounts: string[]): Map<string, PythPrice>` in **one** `getMultipleAccounts`
  call; `findPostingTx(account, postedSlot): string | null` via `getSignaturesForAddress(account, {limit: 25})`
  matched on `slot === postedSlot` (never `getTransaction`: mainnet now carries version-1 transactions).
- `FaucetPort`: `claim(wallet)` → `{ ok } | { retryAfterSec }`.
- `Clock`: `nowSec()`; tests drive time.
- `RpcPool`: ordered URL list, per-call failover on HTTP 429 / 5xx / timeout (8 s) / network error, back-off
  250 ms → 4 s, last-good URL remembered for 60 s. Used by `ChainPort`, `PricePort` and the proxy.

### 6.2 Per-series state machine

States: `idle → live → closing → settling → recovering → idle`, one machine per enabled series. The API's round `status` maps `live` → `live`, `closing` and `settling` → `closing`, and resolved (`recovering`, then archived) → `settled`. Every tick
(`tickSeconds`, or `bellPollSeconds` while any series is within 30 s of its bell or settling) the engine does
one batched Pyth read for all live tokens and one batched market read for all live markets, then steps each
series inside its own `try/catch` (D20). A failed step is logged as
`{series, market, step, code, message}`, retried next tick, and after 3 consecutive failures the series backs off
exponentially (5 s → 5 min); `/healthz` lists failing series. Unhandled rejections are logged and never fatal;
a truly uncaught exception exits and systemd restarts in 5 s (safe: §6.7).

### 6.3 Open

At the series' bell, or at boot, the new round's bell is `nextOpenBell(series, now)`:

1. Price: the settling update of the previous round (D10), or at boot / after a skipped round the latest update,
   which must be ≤ `maxPriceAgeSeconds` old; otherwise skip this round (log `skip stale-price`).
2. Floors (D17) and, on devnet, the top-up check (§6.8). On failure log `skip low-sol` / `skip low-musdc`.
3. **Create transaction** (from `client.ix.*`): compute budget `CU.HEAVY` → `initializeMarket({ authority:
   house, marketId: randomU48(), endTs: bell, name: encodeRoundName(...), initialPriceBps: 5000,
   collateralMint })` → the house's collateral ATA pre-instruction if needed → `depositLiquidity(seedMusdc)`.
   Creation and seeding are one transaction (issue #11). `endTs − now ≥ OPEN_MARGIN_SECONDS` (330) is asserted just
   before sending (program minimum 300). Because `nextOpenBell` picks a bell at least 360 s away, 30 s of build-and-send
   latency still passes; a failed assertion re-picks `nextOpenBell` and rebuilds.
4. **Open-evidence transaction**, sent right after: `accrue(market)` (permissionless; makes the transaction appear
   in the market's history) + a Memo v2 instruction with `encodeOpenMemo({ series, market, feedAccount, price,
   expo, conf, publishTime, postedSlot, pythTx, late })`; `pythTx` is `null` when the posting transaction is not among
   the feed account's last 25 signatures (`postedSlot` still identifies it). If this transaction fails, the round still stands: its
   name carries the open price on-chain, and `/proof` shows "name only" for its open evidence.
5. **Inventory:** withdraw `inventoryShare` of the house's LP shares (price-neutral; the house receives YES+NO).

### 6.4 Re-pricing (while `live`)

- `fair = fairUp(spot, open, σ, bell − now, fairClamp)` with `spot` the latest Pyth price (skip if older than
  `maxPriceAgeSeconds`). `pool = poolUp(market, now)`.
- If `|pool − fair| × 100 > repriceBandPp` and `bell − now > repriceStopSeconds`: compute the swap with
  `repriceSwap`. Target reserves come from the pm-AMM invariant at the market's effective liquidity `L` (the
  helpers' accrued `marketState`): `z* = Φ⁻¹(fair)`, `y* = L·(z*·Φ(z*) + φ(z*))`, `x* = y* − L·z*`. If `x* > x` the
  house pays YES `x* − x` (`yesToNo`, lowering P(Up)); else it pays NO `y* − y` (`noToYes`). `minOut` = the
  quoted output less 50 bps. Tests cross-check the result against the SDK's `priceFromReserves` and the helpers'
  quote within 0.1 pp.
- Inventory short for the needed side: claim LP residuals; still short: withdraw another 10 % of the original
  shares (cap: 50 % withdrawn in total); still short: swap as much as inventory allows and log `inventory-short`.
- YES↔NO swaps are fee-free. The house is its own arbitrageur, so the LVR a dynamic pm-AMM LP pays to outside
  arbitrageurs stays inside the house.

### 6.5 Bell and settle

- On-chain, swaps fail with `MarketExpired (6002)` from `end_ts`. The engine polls Pyth every `bellPollSeconds`
  from bell − 30 s and records the **first update with `publishTime ≥ bell`** (D8).
- `side = close > open ? Up : (close < open ? Down : tieGoesTo)` (D9). YES = Up.
- **Next round first:** open the series' next round with the same update (§6.3).
- **Resolve transaction:** `resolveMarket(side)` + Memo v2 `encodeSettleMemo({ series, market, side, open,
  close, expo, conf, emaPrice, publishTime, postedSlot, pythTx, rule: "first-publish-at-or-after-bell",
  tieGoesTo, late })`. `MarketNotExpired (6003)` (devnet's clock may trail wall time by seconds) is retried every
  5 s.
- No qualifying update within `settleTimeoutSeconds` (600): keep waiting; `/healthz` shows `settle-waiting` for
  that series; nothing else is blocked.
- Engine down at the bell (restart): it uses the earliest update it can still see with `publishTime ≥ bell` and
  sets `late: true` in the memo.

### 6.6 Recover (after resolve; each step checks balances first, so it can run again safely)

`claimLpResiduals` (ignore `NoResidualsToClaim 6011`) → `redeemPair(min(yes, no))` → `claimWinnings` if the
winning balance > 0 → burn the losing remainder → close the house's YES and NO token accounts (rent back). Each
round's realised house P&L (`mUSDC out − seed`) is logged next to the SDK's `expectedTerminalWealth` for the
same seed.

### 6.7 Restart and reconcile (no local state required)

At boot and every hour: `findHouseMarkets()` (filtered `getProgramAccounts`, 10 Helius credits), keep names
that decode as `LT1|…` and `end_ts > now − 48 h`, then per market: unresolved and past the bell → settle (§6.5);
resolved with house tokens or LP shares left → recover (§6.6); live → resume re-pricing (open price from the
name). The chart's price points and the proof index are a cache in `STATE_DIR`; losing them loses only chart
history for live rounds (the proof index rebuilds from the chain).

### 6.8 House top-up (devnet)

Before each open and every 10 minutes: if house mUSDC < `faucet.targetMusdc` and the last claim was ≥
`minIntervalSeconds` ago, `POST faucet.url {"wallet": <house>}`; on 429 store `Retry-After`. The last-claim time
is persisted in `STATE_DIR/faucet.json`.

### 6.9 Gas drip (devnet; D19)

`POST /v1/drip {"wallet": "<pubkey>", "kind": "guest" | "own"}` → one transaction from the gas wallet: a transfer of
`drip.lamports` plus a Memo v2 `LT1 drip <kind>`, once per wallet (also logged in `STATE_DIR/drip.ndjson`: wallet,
kind, ip, signature, time; the memo is the durable record, the log only enforces limits). Refused with 429 and `{"error":
"already-dripped" | "ip-limit" | "daily-cap"}` when the wallet was dripped before, the client IP (from
`X-Forwarded-For`, trusted only when the peer is 127.0.0.1) reached `perIpPerDay`, or the UTC day's total reached
`dailyCapLamports`. Gas-wallet balance below 0.05 SOL also refuses (`daily-cap`). `/healthz` sets
`gas.dripCapHit`.

### 6.10 Memecoin rounds (cut line 3)

`source: "jupiter"` tokens (BONK `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`, WIF
`EKpQGSJtjMFqKZ9KQanSqYXRcF8fBopzLHYxdM65zcjm`; σ 1.5 and 1.6) read `GET
https://lite-api.jup.ag/price/v3?ids=<mint>` (keyless). Settlement = the first successful fetch at or after the bell
(fetched every second from the bell until one succeeds, up to `settleTimeoutSeconds`; `late: true` when the first
success is more than 10 s after the bell); the memo carries `usdPrice`, `blockId`, fetch time and the
SHA-256 of the raw response; `/proof` labels these rounds "off-chain source". The memecoin plan adds the BONK and WIF
`tokens[]` entries and the series `bonk-1h` and `wif-1h` (both **disabled**) to `config/devnet.json`; the base config does not
carry them.

## 7. Read API (`apps/house`, `node:http`, loopback 8787 behind Caddy)

All JSON; CORS `Access-Control-Allow-Origin` echoes an origin listed in `CORS_ORIGINS`; request bodies ≤ 64 KB.

| Route | Response |
|---|---|
| `GET /healthz` | `{ ok, version` (the full 40-character SHA read at boot from `version.txt` in the working directory, the release root)`, engine: { lastTickAgeS, paused: null \| "low-sol" \| "low-musdc", failingSeries: string[], settleWaiting: string[] }, house: { sol, musdc }, gas: { sol, dripCapHit }, rpc: { devnet: "ok" \| "degraded" \| "down", mainnet: … } }`. **200** unless `lastTickAgeS > 60` (then **503**). |
| `GET /v1/rounds` | `{ cluster, serverTime, rounds: Round[] }`: every live round plus the last 3 settled per series. `Round = { market, seriesId, token, status: "live" \| "closing" \| "settled", startTs, bellTs, openPrice, lastPrice, lastPublishTime, poolUpPct, fairUpPct, createTx, openEvidenceTx \| null, settle: null \| { side, closePrice, publishTime, resolveTx, pythTx, late } }` (prices as exact decimal strings) |
| `GET /v1/rounds/:market/prices` | `{ market, points: { t: publishTime, p: string }[] }`, every distinct Pyth update since open |
| `GET /v1/proof` | §8.3 |
| `GET /v1/leaderboard` | §8.4 (cut line 2) |
| `POST /v1/rpc` | JSON-RPC proxy to `RPC_URLS` (§7.1) |
| `POST /v1/drip` | §6.9 |

### 7.1 RPC proxy rules

- Method allowlist: `getAccountInfo`, `getMultipleAccounts`, `getBalance`, `getTokenAccountBalance`,
  `getTokenAccountsByOwner`, `getLatestBlockhash`, `getSignatureStatuses`, `getMinimumBalanceForRentExemption`,
  `simulateTransaction`, `sendTransaction`. Anything else → JSON-RPC error `-32601`.
- `sendTransaction` / `simulateTransaction`: the decoded transaction may only invoke the pm-AMM program, Compute
  Budget, SPL Token, Associated Token Account and Memo programs; otherwise `-32602 "program not allowed"`.
- Batches ≤ 10 calls. Per-IP rate limit 10 requests/s, burst 30 → HTTP 429.

## 8. Proof indexer (a module inside the house; no separate service)

### 8.1 Collection

For every house market (from reconcile): `getSignaturesForAddress(market)` incrementally (until the last seen
signature) every 30 s while the round is live, then one final pass after recovery, then frozen. The gas wallet's
signatures are collected the same way every 10 minutes, and its drip memos give the guest/own labels (§8.2). New signatures
→ `getTransaction(sig, { maxSupportedTransactionVersion: 0 })` → `classifyTx`; a transaction the RPC refuses
(for example a version-1 transaction) is logged and skipped, never fatal. Results append to
`STATE_DIR/proof.ndjson` (one event per line). If the file is missing, the index rebuilds from the chain.

### 8.2 Classification (`classifyTx`, pure)

- pm-AMM instructions are recognised by their IDL discriminators: `swap` (with direction from args),
  `claim_winnings`, `redeem_pair`, `resolve_market`, `initialize_market`, `deposit_liquidity`,
  `withdraw_liquidity`, `claim_lp_residuals`, `accrue`.
- The signer is the actor. Amounts come from the transaction's token-balance changes:
  - **buy** (`usdcToYes`/`usdcToNo`): volume = USDC debited from the trader;
  - **cash-out** (`yesToUsdc`/`noToUsdc`): volume = USDC credited to the trader + both fee halves;
  - **fees:** protocol half = the DAO USDC account's increase; creator half = the house USDC account's increase
    in a non-house swap;
  - **claim:** USDC paid to the trader by `claim_winnings`.
- Actor = house → a house event (re-pricing swap, open, settle, recover), never a trader. Actor ∈ {gas wallet} ∪
  `EXCLUDED_WALLETS` → ignored.
- A trader is a **guest** if a gas-wallet drip transaction to that wallet carries the memo `LT1 drip guest` (rebuilt
  from the gas wallet's on-chain history, so losing the drip log changes nothing); otherwise **own wallet**, including
  own wallets that took a drip with `LT1 drip own`. The label is self-declared by the client at drip time, so `/proof`
  calls it "self-declared", never verified.

### 8.3 `GET /v1/proof`

`{ cluster, generatedAt, totals, byDay: Row[], byToken: Row[], byDayToken: Row[], house, recentTrades, rounds }`.
`Row = { key, uniqueTraders, guestTraders, ownWalletTraders, trades, buys, cashOuts, volumeUsdc,
feesProtocolUsdc, feesCreatorUsdc, claimsUsdc, roundsOpened, roundsSettled }` (days are UTC dates).
`house = { repriceSwaps, repriceTokenVolume, pnlUsdcByDay }`. `recentTrades` = the last 50 trader events
`{ sig, time, wallet, kind, token, side, usdc }`. `rounds` = the last 200 settled rounds with `createTx`,
`openEvidenceTx`, `resolveTx`, `pythTx`, open/close and side. The page links every signature and account to
Solscan with the cluster parameter, and carries the trust model below.

**Trust model** (one paragraph, used verbatim in the README's *How it works* section and in the `/proof` copy): "Longtail's house creates and resolves every round. The pm-AMM has no oracle: the market's authority sets the winner. The house resolves each round from a published Pyth price update (the first one at or after the bell) and writes the evidence on-chain in the resolve transaction: the price, its publish time, the Pyth account and the transaction that posted it. Anyone can check a result against Pyth's own record on Solscan; nobody has to trust the house's word."

### 8.4 Leaderboard (cut line 2)

Rolling 7 days, rounds settled only: realised P&L = cash-outs + claims − buys (gross USDC). Minimum 3 trades;
top 20; ties broken by volume; house and excluded wallets out. Entries: `{ wallet, label: "guest" \| "own",
pnlUsdc, trades, volumeUsdc }`, the wallet shown shortened (`ABCD…WXYZ`) and linked to Solscan.

## 9. The web app (`apps/web`)

### 9.1 Pages and data

- `/` landing, `/app` trade, `/proof` numbers; client routing. `vercel.json` at the repo root (the Vercel project's
  root directory is the repo root, so `config/` and `packages/core` are inside it): `installCommand: pnpm install
  --frozen-lockfile`, `buildCommand: pnpm --filter @longtail/web build`, `outputDirectory: apps/web/dist`, and a
  rewrite of every non-file path to `/index.html`.
- **Featured round** on `/app`: the round named by `?round=<market>` if it is in `/v1/rounds`; else the live round of
  `featuredSeries` (`jup-1h`); else the live round with the nearest bell. Tapping a board card features that round
  (updates `?round=`). After the bell the card keeps the settled round until the user taps "Next <TOKEN> round", which
  features the series' new round.
- Data: `GET /v1/rounds` every 2 s while the page is visible (paused when hidden), `GET
  /v1/rounds/:market/prices` every 5 s for the featured round, `GET /v1/proof` every 30 s on `/proof` and `/`.
  The wallet's balances and token accounts are read through `POST /v1/rpc` every 10 s and after each transaction.
- `polyfills.ts` sets `globalThis.Buffer` and is imported first by `main.tsx`, which then does
  `import("./App")` dynamically.

### 9.2 Wallets

- **Guest** (devnet only, `guestWallets: true`): "Play as guest" creates a keypair stored in `localStorage` under
  `longtail.guest.v1.<cluster>`, calls the pm-AMM faucet directly from the browser (it answers CORS `*`), then
  `POST /v1/drip` with `kind: "guest"`, and shows "1,000 mUSDC ready". The wallet sheet offers **Back up key** (shows the secret with a
  devnet-only warning), **Forget**, and **Top up** (faucet re-claim, disabled with a countdown until an hour has
  passed).
- **Own wallet:** Phantom and Solflare through Wallet Standard (`@solana/wallet-adapter-react`). On devnet the
  sheet tells users to switch the wallet to devnet; they may also use the drip once, with `kind: "own"`.
- Mainnet configuration hides the guest option and the drip.

### 9.3 One-tap flows

- **Buy:** amount chips 1 / 5 / 25 mUSDC (default 5). Tap Up or Down → fresh market account via the proxy →
  `quoteSwap` → transaction: compute budget `CU.HEAVY`, idempotent create of the YES and NO token accounts,
  `swap(usdcToYes | usdcToNo, amount, minOut)` → sign (guest silently, own wallet one approval) → send through the
  proxy → poll `getSignatureStatuses` every 1 s for up to 60 s → position refresh and a Solscan link.
- **Position:** "You hold 9.8 Down · Cash out 6.10", where the value is a live quote of selling everything now.
- **Cash out:** one tap sells all the YES and NO the wallet holds in that round (`yesToUsdc` and/or `noToUsdc`)
  and closes both now-empty token accounts in the same transaction.
- **Claim** (after settle): one transaction `claimWinnings` + burn the losing remainder + close both accounts.
  A losing position shows **Clear** (burn + close, returns the rent).
- **To claim:** past-round positions found by matching the wallet's token accounts to house markets from
  `/v1/rounds`.

### 9.4 The bell (the dealt moment on `/app`)

When the featured round's countdown reaches 0 the card shows "Settling…" (`status: closing`), then the result
(`settled`): side, close vs open, links to the resolve transaction and the Pyth posting transaction, the
user's Claim or Clear button, and "Next <TOKEN> round open at 50 %", which features the new round. The skill
deals the moment's form. The round card always shows the rule in one line: "Up wins if <TOKEN> closes at or above
its open price." (D9).

### 9.5 Error copy (`core/errors.ts`)

| Condition | Copy |
|---|---|
| `MarketExpired 6002` | Round closed |
| `SlippageExceeded 6007` | Odds moved. Tap again (the next tap re-quotes) |
| token insufficient funds | Not enough mUSDC. Top up |
| fee payer has no SOL | Need devnet SOL. Get gas (calls the drip) |
| wallet rejected | Cancelled |
| confirmation timeout | Still pending. Check Solscan (link) |

The final wording follows the skill's copy rules; the meaning stays.

### 9.6 Share card (cut line 1)

After a win: a PNG drawn on a canvas (token, side, entry odds, payout, round time, `longtail.suitz.xyz`),
shared through the Web Share API with files, else downloaded.

### 9.7 Design-skill rules for every page

- Each UI task's executor reads `~/.claude/skills/design-taste-frontend/SKILL.md` in full before writing code.
- Kind `software`; category "prediction markets"; primary action per page: `/` "Open the app", `/app` "Buy Up
  or Down", `/proof` "Verify on Solscan".
- `/app`: hero = the live round card (odds, countdown, Up/Down); dealt moment = the bell (§9.4). `/proof`: hero =
  the headline numbers; its moment is dealt by the skill. `/`: built entirely from the skill's run.
- The gate runs per page against the **built** app served by `vite preview` on `http://localhost:4173/<page>`
  with a **fixture API** on `http://localhost:4174` (static JSON of live, closing and settled rounds, proof
  numbers), through `apps/web/scripts/run-taste-gate.mjs <page>`, which builds with `VITE_API_URL` pointing at
  the fixture, starts both servers, runs
  `node ~/.claude/skills/design-taste-frontend/scripts/gate.mjs --start http://localhost:4173/<page> --root dist --kind software --category "prediction markets" --primary "<primary>"`,
  prints its output and exits with its status. A UI task is accepted only on `GATE: PASS` plus the skill's §5
  checklist; `GATE: OPEN` after three rounds goes to the builder.
- The gate's state (`apps/web/.taste-skill/*.json`, including any waivers, at most 5, each with its reason) is
  committed; its screenshots are git-ignored.

### 9.8 The kit-files check task

`node scripts/check-kit-files.mjs` prints `KIT FILES: PASS` or lists failures and exits 1. It fails when:
(a) a file under `apps/web/public/assets/` (other than `LICENSE-taste-skill.txt`) is not byte-identical to the
same relative path under `$TASTE_SKILL_DIR/assets/` (default `~/.claude/skills/design-taste-frontend`);
(b) such a file is not referenced by any page source (`apps/web/index.html`, `apps/web/src/**`);
(c) `LICENSE-taste-skill.txt` is missing or does not name `github.com/Leonxlnx/taste-skill` and the MIT licence;
(d) any tracked file outside `apps/web/public/assets/` is byte-identical to a skill file, or any path named
`SKILL.md`, or any path under a `references/`, `scripts/` or `library/` directory copied from the skill, exists
in the repo. If the skill directory is absent it prints `KIT FILES: SKIP (skill not installed)` and exits 0
(judges' clones).

## 10. Operations (VPS)

### 10.1 Facts (H0 preflight, run by the guide 2026-12-04)

Ubuntu 26.04.1 LTS, kernel 7.0 x86_64, 2 CPUs, 7.7 GB RAM (6.7 GB available), no swap, 74 GB free, UTC, chrony
synced. git 2.53.0; no Node, pnpm, Docker, Caddy, nginx or cloudflared. Listening: sshd :22,
systemd-resolved 127.0.0.53/54:53, and the builder's own loopback ports **19649 and 43589 (never used)**. Nothing on
80/443. ufw inactive; the AWS security group governs inbound. Outbound to devnet and mainnet RPC: 200.

### 10.2 Layout

```
/opt/longtail/node/            Node 22 (v22.23.4, linux-x64, SHA-256 checked), owner root
/opt/longtail/repo/            git clone (deploy key), owner longtail
/opt/longtail/releases/<sha>/  built releases (last 5 kept), owner longtail
/opt/longtail/current -> releases/<sha>
/etc/longtail/                 root 700: house.env, house-keypair.json, gas-keypair.json (each root 600)
/var/lib/longtail/             StateDirectory (price points, proof.ndjson, drip.ndjson, faucet.json)
/usr/local/bin/caddy           pinned static binary (checksum checked), user caddy, /etc/caddy/Caddyfile
/home/longtail/.ssh/longtail_deploy   read-only deploy key (longtail 600)
```

### 10.3 `longtail-house.service`

`User=longtail`, `WorkingDirectory=/opt/longtail/current`,
`ExecStart=/opt/longtail/node/bin/node apps/house/dist/house.cjs`, `EnvironmentFile=/etc/longtail/house.env`,
`LoadCredential=house-key:/etc/longtail/house-keypair.json`, `LoadCredential=gas-key:/etc/longtail/gas-keypair.json`,
`Environment=HOUSE_KEYPAIR_PATH=%d/house-key`, `Environment=GAS_KEYPAIR_PATH=%d/gas-key`,
`Environment=NODE_OPTIONS=--max-old-space-size=512`, `StateDirectory=longtail`, `Restart=always`,
`RestartSec=5`, `MemoryMax=768M`, `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes`,
`PrivateTmp=yes`, `WantedBy=multi-user.target`.

### 10.4 Caddy

`/etc/caddy/Caddyfile`: `longtail-api.suitz.xyz { reverse_proxy 127.0.0.1:8787; encode gzip; header -Server }`.
Caddy is installed by `setup.sh` with **the site off**; `setup.sh --enable-site` first checks that
`longtail-api.suitz.xyz` resolves to the instance's public IPv4 (read from the AWS instance metadata service,
IMDSv2) or one of its interface addresses, refuses otherwise (no early ACME failures against Let's Encrypt's limits), then writes the Caddyfile and
starts Caddy.

### 10.5 Scripts (all idempotent; run by the builder, never by an agent on the VPS)

- `ops/preflight.sh`: the read-only H0 probe (records what was run).
- `ops/setup.sh` (root): user `longtail`, directories, Node, pnpm via corepack (10.33.0), Caddy binary + user +
  unit (site off), the deploy key (prints the public half), `/etc/longtail` with `house.env` from
  `house.env.example` if absent, the systemd unit (installed, not started). `--swap 2G` adds an optional swap file
  (H2b). `--enable-site` as §10.4. Refuses to proceed if port 8787 is in use by another process.
- `ops/deploy.sh [--smoke] [<ref>]` (root, drops to `longtail` for git and builds):
  1. `git fetch` in `/opt/longtail/repo`; resolve `<ref>` (default `origin/main`) to a SHA.
  2. If `releases/<sha>/.complete` is absent: export the tree to `releases/<sha>`, `pnpm install --frozen-lockfile
     --filter @longtail/house...`, `pnpm --filter @longtail/house build`, write `version.txt`, touch `.complete`.
  3. `--smoke`: run `systemd-run --wait --pipe --uid=longtail -p LoadCredential=house-key:… -p
     LoadCredential=gas-key:… -p EnvironmentFile=/etc/longtail/house.env -p WorkingDirectory=releases/<sha>
     /opt/longtail/node/bin/node apps/house/dist/smoke.cjs` and exit with its status (no switch, no restart).
  4. Otherwise: remember the previous `current`, switch `current` atomically, `systemctl restart
     longtail-house`, poll `http://127.0.0.1:8787/healthz` for up to 60 s for HTTP 200 with `version == <sha>`.
     On failure switch back, restart, print the reason, exit 1. Same SHA already current and healthy → no-op.
  5. Keep the last 5 releases.
- `ops/backup-key.sh` (root, H5): `gpg --symmetric --cipher-algo AES256` of both key files into
  `/root/longtail-keys-<date>.tar.gpg`, then verifies by decrypting to a pipe and comparing SHA-256. The builder
  copies the file off the box and keeps the passphrase in a password manager. Devnet keys only.
- `apps/house/dist/keygen.cjs <path>` (run as root with the pinned Node): writes a new Solana keypair JSON (mode
  600) and prints its public key. Used for the house and gas keys at H5.

### 10.6 Smoke (`apps/house/dist/smoke.cjs`, run only through `deploy.sh --smoke`, H7)

Against devnet with the real house and gas keys: (1) open a `smoke`-series round on JUP whose bell is `now + 360` s
rounded up to the next whole minute, with a 50 mUSDC seed and its evidence memo; (2) a **fresh guest**: new keypair → pm-AMM faucet → gas drip function → buy Up 5 →
cash out → buy Down 5; (3) one forced re-price swap; (4) wait for the bell, settle with evidence; (5) guest
claims or clears, closes accounts; (6) house recovers. It prints each signature with a Solscan link, the guest's
SOL before and after (rent returned), and `SMOKE: PASS` or the failing step. Cost ≈ 0.03 SOL + 0.01 SOL drip.
The smoke guest's wallet goes into `EXCLUDED_WALLETS`.

### 10.7 Runbook (`ops/runbook.md`)

Order of gates (§11), commands for each, the `/healthz` fields, `journalctl -u longtail-house` recipes, how to
switch on `jup-demo` (`SERIES_ENABLED`, restart), how to rotate the Helius URL, the backup/restore steps, and
the **drip trade-off**: rounds and drips draw on one SOL budget. At the defaults that is about 50 new guests a day;
more guests means cutting a series or funding more SOL.

**H6 funding notes** (in the runbook's H6 step):
- **mUSDC:** the house's first 1,000 mUSDC funds three series: each open needs the 250 seed plus the 250 floor, so
  the fourth series waits for the first automatic top-up an hour later, or the builder claims twice, an hour apart.
- **Devnet SOL:** devnetfaucet.org gives 20 SOL per claim (GitHub sign-in). Start the house with 10–12 SOL and the
  gas wallet with 2 SOL, then top up daily (the house uses about 2.7 SOL a day at the defaults). The floors protect:
  below 0.5 SOL the engine stops opening rounds and keeps settling.

## 11. Human gates (in execution order)

| # | Gate | Profile |
|---|---|---|
| H0 | VPS preflight (done 2026-12-04) | account |
| H1 | AWS security group: allow inbound 80 and 443 | account |
| H2 | Run `ops/setup.sh` on the VPS | deploy |
| H2b | Optional: `ops/setup.sh --swap 2G` | deploy |
| H3 | Add the printed public key as a **read-only** deploy key on `Dotman-Bei/longtail` | account |
| H4 | Vercel DNS: explicit `A` record `longtail-api` → the VPS public IPv4 (overrides the wildcard; use an Elastic IP, or re-point the record after any instance stop/start). Check `dig +short A longtail-api.suitz.xyz` = the VPS address; `dig +short CAA suitz.xyz` empty or includes `letsencrypt.org` | account |
| H5 | Generate the house and gas keys with `keygen.cjs` into `/etc/longtail/`, fill `house.env`, run `ops/backup-key.sh` and copy the backup off the box | secret |
| H6 | Fund the house (start 10–12 devnet SOL from devnetfaucet.org, then top up daily; ~30 SOL over the event) with the first 1,000 mUSDC faucet claim, and the gas wallet (start 2 SOL; ~5.5 over the event). Notes in §10.7 | faucet |
| H7 | `deploy.sh --smoke` → `SMOKE: PASS` | wallet |
| H8 | `setup.sh --enable-site`, then the first `deploy.sh` → healthy | deploy |
| H9 | Every later `deploy.sh` | deploy |
| W1 | Link the Vercel project to the repo (root directory = the repo root; the committed `vercel.json` sets install, build and output), set `VITE_API_URL` and `VITE_CLUSTER`, deploy | deploy |
| W2 | Add `longtail.suitz.xyz` to the Vercel project | account |
| G1 | Claim the Helius plan; put the URLs first in `RPC_URLS` / `PYTH_RPC_URLS`; `deploy.sh` (or restart) | account |
| G2 | Make the repo public before submitting (check the history holds no secrets) | submission |
| G3 | Submit (form fields from the submission draft) | submission |

## 12. Budgets

### 12.1 SOL (devnet, Dec 5–15 = 11 days)

| Item | Per day | 11 days |
|---|---|---|
| Rounds: 96 × 0.0278 SOL rent (measured) | 2.67 | 29.4 |
| House fees (~70 tx/round × 5,000 lamports) | 0.03 | 0.4 |
| Drip cap 0.5 SOL/day (≈ 50 guests) | ≤ 0.5 | ≤ 5.5 |
| Smoke + a few hours of `jup-demo` | — | ≈ 0.5 |
| **Total** | | **≈ 36 SOL** (house ~30.5, gas ~5.5) |

The house's YES/NO token accounts (~0.0015 SOL per round) come back on close.

### 12.2 mUSDC (house)

Working capital 4 × 250 = 1,000 locked. Worst case (outside arbitrageurs take all LVR: an LP "end[s] with half of
their initial wealth in expectation") = 125 per round = 12,000/day = 500/hour, covered twice by the faucet's
1,000/hour. Expected case ≈ break-even plus the 1 % creator fee, because the house re-prices itself. Start: one
1,000 claim at H6; the top-up reaches the 3,000 target within about three hours.

### 12.3 Helius credits (defaults; most calls 1 credit, `getProgramAccounts` 10)

| Use | Credits/day |
|---|---|
| Pyth batched reads (mainnet), 5 s ticks + 1 s around bells | ~26,000 |
| Market batched reads (devnet) | ~17,000 |
| House sends + confirmations | ~33,000 |
| Proof indexer | ~19,000 |
| Browser traffic via proxy (~200 sessions, ~1,000 trades) | ~8,000 |
| Balances, evidence lookups, hourly reconcile, gas-wallet history | ~3,000 |
| **Total** | **~110,000/day ≈ 1.2 M to Dec 15 (12 % of 10 M)**; peak a few requests/s of 50 |

## 13. Testing strategy

- **core:** vitest unit tests with real fixtures captured read-only at plan time: a JUP `PriceUpdateV2`
  account (base64), devnet pm-AMM transactions (a buy, a cash-out, a claim, a house YES↔NO swap) for
  `classifyTx`; property tests for `fairUp` (monotone in spot, 0.5 at open, clamps) and `repriceSwap`
  (lands within 0.1 pp of target against the SDK's `priceFromReserves`).
- **house:** the engine state machine against fake ports with a driven clock (open, inventory, re-price,
  bell, tie rule, late settle, 6003 retry, recover idempotence, reconcile after restart, floors, top-up timing,
  per-series isolation, back-off); API tests with real `node:http` on an ephemeral port (CORS, health codes,
  proxy allowlist, program check, rate limits, drip limits); a bundle test that `dist/house.cjs --self-check`
  loads the SDK and exits 0 without network.
- **web:** vitest + Testing Library for the trade flow with a fake wallet and fake RPC (buy, cash out, claim,
  error copy), and the design gate per page (§9.7).
- **ops:** `bash ops/test/run.sh` exercises `deploy.sh` with PATH shims for `git`, `pnpm`, `systemctl`,
  `systemd-run` and `curl` (fresh deploy, no-op redeploy, failed health → rollback, `--smoke` never switches),
  plus `bash -n` on every script.
- **On-chain:** only the builder's smoke (H7), never an executor.

## 14. Plans, schedule, cut line

| Plan file (`docs/superpowers/plans/`) | Subsystem id | Scope | Lands |
|---|---|---|---|
| `2026-12-04-longtail-core.md` | `core` | workspace scaffold, config, fair, pyth, schedule, names, memo, pool/reprice, quote, classify, errors, helpers copy | Dec 4 evening |
| `2026-12-04-longtail-house.md` | `house` | SDK import + bundle proof, RpcPool, ports, engine (open, inventory, re-price, bell, settle, recover, reconcile), isolation, floors, top-up, drip, read API (`/healthz`, `/v1/rounds`, prices), proxy, keygen, smoke | Dec 5 |
| `2026-12-04-longtail-indexer.md` | `indexer` | proof indexer (collection, `classifyTx` wiring, guest labels from drip memos, persistence, rebuild), `GET /v1/proof`; `GET /v1/leaderboard` (cut line 2) | Dec 6 |
| `2026-12-04-longtail-ops.md` | `ops` | preflight, setup, unit, Caddyfile, deploy (+ harness), backup-key, env example, runbook; gate tasks H1–H9 | Dec 5 |
| `2026-12-04-longtail-app.md` | `app` | Vite scaffold + polyfills, fixture API + gate runner, kit runtime files + MIT notice + check task, wallets, board + round hero, one-tap buy / cash out / claim, bell, To claim; W1, W2 | Dec 5–6 |
| `2026-12-04-longtail-proof.md` | `proof` | `/proof` page; leaderboard (cut line 2); share card (cut line 1) | Dec 6–7 |
| `2026-12-04-longtail-landing.md` | `landing` | `/` from the skill | Dec 7 |
| `2026-12-04-longtail-memecoin.md` | `memecoin` | Jupiter price source + `bonk-1h`, `wif-1h` (cut line 3) | Dec 7 if time allows |
| `2026-12-04-longtail-launch.md` | `launch` | README (R1 web-app schema), mainnet read-only config check, G1–G3 | Dec 7 |

**Schedule:** Dec 4 spec approved by midday, plans + manifest + review tonight; the builder runs H1–H6 and G1 in
parallel. Dec 5: core and house green → H7 → H8 (engine and API live on devnet). Dec 5–6: the app → W1/W2,
public by midday Dec 6. Dec 7: `/proof`, landing, README; submit early (edits allowed until the deadline). Dec 8:
polish and the demo video with `jup-demo`; hard stop 18:00 WAT.

**Cut line (D28):** share card (1), leaderboard (2), memecoin rounds (3). The engine, the one-tap flow and the
`/proof` numbers are never cut. The manifest validation adds a seventh check: no uncut task depends on a task with
`cut_line`.

## 15. Submission notes

The submission draft (`docs/gates/submission-draft.md`) states plainly that the repo `Dotman-Bei/longtail` was
created on 2026-12-03 and all code is new in the hackathon window (D27); it names the pm-AMM program, the
devnet cluster, the `/proof` URL as the Traction evidence, the "Why the pm-AMM" argument from the brief, and
the trust model (§8.3). The README task (launch plan) carries the same trust-model paragraph.
Build-time facts (live URLs, demo video, numbers) are marked `TBD-post-build`.

## 16. Risks

| Risk | Mitigation |
|---|---|
| Spark may not count devnet traction | `/proof` reports honest numbers per cluster; the mainnet path is configuration the builder can choose |
| A Pyth feed stops being sponsored | freshness check skips opens and re-pricing; the board shows the series paused |
| No Helius by Dec 5 | ordered fallback to public RPC; raise `tickSeconds` if public RPC throttles |
| pm-AMM program upgraded mid-event (single-key upgrade authority) | smoke + health; engine errors are isolated per series |
| House key loss | encrypted offline backup (H5) |
| Drip or proxy abuse | per-IP and daily caps; proxy allowlist and program check |
| Faucet down | floors pause opens; `/healthz` shows it; the builder can fund manually |
| Devnet clock trails wall time | `6003` retry every 5 s |
| Gate rounds exhausted | `GATE: OPEN` goes to the builder |
| Windows path with a space | scripts quote every path; the house builds on the VPS (Linux) |
| The VPS public IP changes on an instance stop/start (no Elastic IP) | H4 uses an Elastic IP or the builder re-points the record; `setup.sh --enable-site` re-checks DNS |

## 17. Verified facts behind this design (read-only probes)

| Fact | How | When |
|---|---|---|
| npm `@pm-amm/sdk@0.2.0` hardcodes `PROTOCOL_DAO = 4qXy…QEph` (pack open question 4 closed); its ESM build imports `BN` by name from CJS `@anchor-lang/core`; `send.swap` sets `CU.HEAVY` | tarball read | 2026-12-03 |
| No close instruction in the IDL; the only event is `LZeroSuggestion` (swaps emit none) | IDL | 2026-12-03 |
| `withdraw_liquidity` requires `!market.resolved`; `resolve_market` requires `now ≥ end_ts` and does a final accrual releasing reserves to LPs; `claim_lp_residuals` works any time; `accrue` takes only the market (no signer) | program source + IDL | 2026-12-04 |
| Market creation (create + seed, one tx) locks **0.0278 SOL** rent, fee 5,000 lamports, 540k–830k CU; devnet swaps use 570k–650k CU | 3 devnet txs | 2026-12-04 |
| Devnet rent minimums today: 165-byte token account 0.000754475 SOL; 82-byte mint 0.00054075 SOL | `getMinimumBalanceForRentExemption` | 2026-12-04 |
| The pm-AMM faucet gives 1,000 mUSDC and pays the recipient's ATA, **0 SOL** (14 of 14 claims); it answers CORS `Access-Control-Allow-Origin: *` | devnet txs + OPTIONS | 2026-12-03/04 |
| Pyth push cadence: SOL ~1 s; JUP, JTO, PYTH ~53 s median (faster on moves); a JUP update traced to its posting transaction by `posted_slot` | mainnet `getSignaturesForAddress` | 2026-12-04 |
| Event page: deadline unchanged; judging through 15 December | live page | 2026-12-03 |
| `Market` account discriminator `[219,190,213,55,0,227,198,154]`; `authority` is its first field (offset 8) | IDL | 2026-12-04 |
