# Runsheet — Solana "Perps and Prediction Markets" hackathon

Guide seat: mission control. Updated and committed after every decision. Written 2026-12-03.

## Event
- **Name / URL:** Perps and Prediction Markets (Solana Foundation) — https://hackathons.solana.com/hackathons/perps-and-prediction-markets
- **Deadline:** **Tue 2026-12-08, 4:00 pm ET = 21:00 UTC = 22:00 WAT** (live page, read 2026-12-03). Edits allowed until close. Judging through 2026-12-15.
- **Runway at kickoff:** ~5 days (Dec 3 → Dec 8 22:00 WAT).
- **Field (2026-12-03):** 1,411 registered, 98 submissions so far. The page shows the user as "Registered" (button state, verify before submit).
- **Prizes:** $50,000 main track (Solana Foundation, 6 ranked: $9,900 / 9,000 / 8,500 / 8,000 / 7,500 / 7,100) + $1,000 sponsor bounty.
- **Main-track judging (one question):** "could this be a real product that people will actually use?" — real user + problem, working end-to-end demo, a reason it belongs on Solana, quality of execution. Extending an existing project: say what is new.
- **Sponsor bounties on the page:** (1) **Best use of the pm-AMM by PREDICT / Spark — $1,000 investment (not a grant) + Spark support to raise up to $25k on Backable.** Criteria in order of weight: **Traction (biggest: real on-chain users, trades, volume, fees on the pm-AMM)**, Why the pm-AMM, Narrative, Depth of pm-AMM integration, Product today, Standalone potential. Eligibility: pm-AMM core, not a mock; public repo + short demo. (2) OrbitFlare free RPC and (3) Helius 1-month Developer plan — perks for all participants, NOT competitions.
- **Submit requirement:** at least one link (GitHub, live demo or video); one submission per team; work must be built during the hackathon.

## Project repo
- **`Dotman-Bei/longtail`** (private). Created by the guide 2026-12-03 as `perps-and-prediction-markets-2026` per `references/repo-bootstrap.md`; renamed by idea-forge Step 4 after the brief landed (old name redirects on GitHub). Every kickoff's `REPO:` carries `Dotman-Bei/longtail`.
- Local clone: `C:\Users\bamig\Documents\VIBE CODE\Hackathons\perps-and-prediction-markets-2026` (folder keeps the OLD event name; origin already points at longtail; sibling of the kit; the path has a space).
- Kit: `C:\Users\bamig\Documents\VIBE CODE\Hackathons\build-system` (`~/hackathons/build-system` does not exist on this machine).

## Tollgate
- Report: `docs/tollgate/2026-12-03-tollgate.md` (Step 0a Stage 0, commits 129b44d/05f665b). No kickoff is handed over for a BLOCKED step.
- Guide pre-probe 2026-12-03 (informational, NOT the report): git OK · gh OK (Dotman-Bei) · claude-in-chrome responding in the guide session · node v22.23.4 · pnpm 10.33.0 · rustc/cargo 1.99.0 · Windows-side anchor-cli 0.30.1 (stale; ignore) · Windows-side `solana` MISSING (expected). **WSL Ubuntu-24.04: solana-cli 3.1.9 (Agave), cargo-build-sbf 3.1.9, platform-tools v1.52, anchor 1.0.2 via avm, node v24.22.3.** Disk: 52 GB free.
- Known gotcha (from Blitz v10): Agave 3.1.10 is also installed in WSL; a bare `anchor --version` outside a workspace pinned with `solana_version` can flip the active Agave to 3.1.10. Probe Anchor as `~/.avm/bin/anchor-1.0.2 --version` or from inside the program dir; fix with `agave-install init 3.1.9`.
- Verdicts (read by the guide 2026-12-03): **0a CLEAR · 0 CLEAR · 1 CLEAR · 2 CLEAR (stack rows pending the architect) · 2.5 CLEAR with conditionals (row 6 computer-use FAIL in the 0a session, row 12 elevenlabs FAIL; the 2.5 card re-probes) · 3 CLEAR with conditionals (row 7 inbox NOT PROBED, row 6; the Step-3 card must probe them)**. Routing: opus=claude-opus-5-5, sonnet=claude-sonnet-5-5, haiku=claude-haiku-5-5, per-spawn effort, no env-knob warnings. `.claude/agents/` not yet installed (the throwaway tab before Step 2 does it).

## Goal
Win the sponsor track. Read as: the Spark / $PREDICT **pm-AMM bounty** (the only competitive sponsor prize on the page), with the main track as a same-build double-dip.

## Strategy decisions
- **Steps:** run 0a (scoped), 0, 1, 2, 3 (both passes), and 2.5 only as a lean cut. Reason: the bounty is won on pm-AMM facts (program address, SDK, whether it is on mainnet) that the pack must supply, and the user has no idea yet.
- **Track shortlist (≤3):**
  1. **Spark pm-AMM bounty**, primary. Skills overlap (TS/React front end, DeFi/AMM maths); the $1,000 is small but the Backable raise (≤$25k) is the real upside, and ~98 submissions of which few will have pm-AMM at the core.
  2. **Main track, prediction markets** — the SAME build. A product with pm-AMM at its core, a real user and a working demo scores on both rubrics.
  3. **Fallback main-track wedge (Trading/Infrastructure, e.g. a risk dashboard or agent terminal over existing Solana markets)** — only if 0a finds pm-AMM is not usable in 5 days (no live deployment/SDK). Decided after the pack, not before.
- **Risk appetite: `safe-feasible`.** 5 days; both rubrics reward a working end-to-end product (Spark: Product today + Depth; main: working demo + execution); the stack (pm-AMM SDK, Anchor/Rust) is outside the user's listed skills. Spark's biggest weight is traction, which a half-built novel idea cannot earn. User decides.
- **Sponsor depth for 0a:** DEEP — Spark / $PREDICT pm-AMM (predict-pm-amm.dev docs, program ids, network(s) it is live on, SDK/IDL, examples, fee model, futarchy proposal #002, any live app/volume stats); the main-track rules, judges and launch video. SHALLOW — Helius, OrbitFlare (free-RPC claim steps only). Also capture the judges named on the page (search shows Phoenix, World, Solflare) and prior art (existing Solana prediction markets and perps).
- **Calendar fit (guide's call):** fits ONLY with a small, single-wedge MVP. Plan: Dec 3 pack + brief + start spec; Dec 4 spec/plans done; Dec 4–7 build; Dec 7 green + deploy + submit early (edits allowed to close); Dec 8 morning demo/polish; hard stop 18:00 WAT Dec 8, four hours of buffer. **Traction is Spark's biggest weight**: a public, live product with real pm-AMM trades must exist by ~Dec 6, so deploy and onboarding cannot wait for the end. If pm-AMM is only on devnet, traction is devnet traction; the pack must say which.
- **Mode:** guided (default).
- **Frontend (web UI is likely):** design-taste-frontend (github.com/Leonxlnx/taste-skill, installed at `~/.claude/skills/design-taste-frontend/`) is the ONLY source of truth for every product frontend. Never copied into the repo. The three source-of-truth lines go verbatim at the top of the architect and Step 2 orchestrator kickoffs; executors read its SKILL.md in full for every UI task; the orchestrator accepts a UI task only after `scripts/gate.mjs` and the section 5 checklist pass.

## Step status
| Step | Status | Artifact | Verified | Seat settings |
|---|---|---|---|---|
| 0a | **done** | `docs/resources/2026-12-03-perps-prediction-markets/` (INDEX, event, tracks, sponsors/{spark-predict-pm-amm,helius,orbitflare}, prior-art) + tollgate, pushed 05f665b | guide 2026-12-03: deadline/criteria match the live page; pm-AMM file is deep (addresses, SDK, fees, gotchas, on-chain stats); tollgate CLEAR | claude-opus-5-5 · high |
| 0 | **done** | `docs/idea-forge/2026-12-03-longtail-brief.md` (48dd145, pushed). Product **Longtail**: rolling up/down rounds on long-tail Solana tokens over the pm-AMM; house round engine + mobile web trade app + proof page/leaderboard | guide 2026-12-03: all sections present; feasibility notes carry pm-AMM ids/signatures/traps; re-tested Hermes 401, Jupiter Price v3 keyless 200, JUP Pyth push feed 8 s old | claude-opus-5-5 · max |
| 1 | pending | spec + plans + manifest | — | opus · xhigh |
| 3 preflight | pending | `docs/gates/*-gate-ledger.md` | — | sonnet · high |
| 2 | pending | built tasks | — | opus · high |
| 2.5 | pending | `docs/demo/` | — | sonnet · high |
| 3 closing | pending | ledger + submission | — | opus · high |

Guide seat: claude-sonnet-5-5, effort high (attested by the user's session settings).

## Calendar-fit call (guide, after the brief, 2026-12-03 evening)
Fits, tight (~4.5 days to 22:00 WAT Dec 8). Longest pole = the round engine (create, seed, re-price, resolve, recycle). Schedule: architect done by midday Dec 4; engine + app on devnet and PUBLIC by Dec 5-6 (traction needs days of exposure); Dec 7 green + submit early (edits allowed); Dec 8 polish only, hard stop 18:00 WAT. **Cut order if behind (user-approved in the architect dialogue, never a hand-trim of the brief):** share card, then leaderboard, then memecoin (Jupiter Price v3) rounds; NEVER cut the engine, one-tap buy/cash-out/claim, or the proof page numbers. Money shot runs on JUP via the keyless Pyth push feed.

## Next action
User opens a new chat tab in VS Code on the project repo, sets opus · xhigh, pastes the Step 1 (architect) kickoff. In parallel the user does the day-1 human items (Helius claim, devnet SOL, Spark question, pick a host for the long-running engine).

## Open blockers
- **Host for the long-running round engine** (must run Dec 5 through Dec 15; Vercel cron is not enough). Architect to choose; any new account/billing is a human gate (Step 3 preflight).
- **Devnet SOL for rent:** ~0.04-0.05 SOL per round, ~4-5 SOL/day at 4 tokens hourly; budget ~25-40 SOL through Dec 15 or size the cadence down. Kit playbook: `references/faucets/solana-devnet.md`.
- **Helius claim** (human): dashboard.helius.dev signup, then message Telegram @bradyowen with the signup email. OrbitFlare lapses ~Dec 8.
- Pyth feeds: only SOL, JUP, PYTH, JTO fresh on mainnet push feeds; BONK/WIF stale. Check a feed's age before opening a round.
- **Open question (decides the traction strategy):** does devnet activity count as pm-AMM "Traction" (bounty's biggest weight)? No source says. User asks on t.me/sparkdotfun/4496 or @mathis_btc. Mainnet traction needs real USDC (human-only spend, user's call; mainnet today: 13 markets, ~147 txs ever, so any real usage stands out).
- pm-AMM facts: program `GV1FMGHRYBjQLaghE5fnGuYCuCcpdt3GD5xEX3TwN16y` live on devnet + mainnet (same id); `@pm-amm/sdk` 0.2.0 TS-only (no Rust needed); manual resolution, no oracle. Verify at architect/executor time that 0.2.0 derives the post-Sprint-25 DAO before any mainnet swap.
- Pack gaps (carried): launch video not transcribed; Telegram/X not readable; mainnet USDC volume not computed; submit-form fields unknown (Step 3 reads them).
- RPC: OrbitFlare's free week likely lapses around deadline day; use Helius (1 month) for anything that must stay up through judging (to Dec 15).

## Decisions log (user decisions, 2026-12-04)
- **Engine host:** the user's own always-on VPS (ssh alias `bei`, user `ubuntu`), NOT Railway. Web app on Vercel. Never run pipeline sessions on the VPS (laptop has Chrome tools, wallet, gate; the VPS only runs the finished engine; it pulls from GitHub on deploy).
- **Hostnames:** web app `longtail.suitz.xyz` (Vercel); engine read API `longtail-api.suitz.xyz` (VPS behind Caddy). `suitz.xyz` DNS is on Vercel nameservers with a wildcard to Vercel; the user adds an explicit A record for `longtail-api` in the Vercel dashboard BEFORE Caddy first starts.
- **Design-kit files in the repo (user "go ahead", option A):** only the kit files the pages load, byte-identical, under `apps/web/public/assets/` with the MIT notice; nothing else from the skill (no SKILL.md, references, scripts, library); a check task fails if any other skill file appears; the gate always runs from `~/.claude/skills/`. A narrow, user-approved exception to "never copied into the project repo", recorded in the spec.
- **VPS preflight (guide ran it read-only over ssh, 2026-12-04):** Ubuntu 26.04.1 LTS (AWS kernel), 2 CPU, 7.7 GB RAM (5.5 GB free), no swap, 74 GB free disk, UTC with chrony synced; passwordless sudo; git 2.53 only (NO node, npm, pnpm, caddy, nginx, docker, cloudflared); ports 80/443 free, only sshd and two loopback app ports (19649, 43589, other tools of the user's; avoid) listening; ufw inactive (AWS security group governs inbound: user must open 80 and 443); user `longtail` absent; outbound to devnet and mainnet RPC OK. Caddy: use the static binary (apt repo may not cover 26.04); systemd, not Docker.
- **Rent:** measured 0.0278 SOL per round (not 0.04-0.05); default 4 tokens hourly is about 2.7 SOL/day, about 29 SOL for Dec 5-15.
- **Extra human gate:** open inbound 80 and 443 in the AWS security group for the instance.
