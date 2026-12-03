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
- `Dotman-Bei/perps-and-prediction-markets-2026` (private), created by the guide 2026-12-03 per `references/repo-bootstrap.md`. Event-named; idea-forge Step 4 renames it once the project is named — update this line then.
- Local clone: `C:\Users\bamig\Documents\VIBE CODE\Hackathons\perps-and-prediction-markets-2026` (sibling of the kit; the path has a space).
- Kit: `C:\Users\bamig\Documents\VIBE CODE\Hackathons\build-system` (`~/hackathons/build-system` does not exist on this machine).

## Tollgate
- Report: none yet. Step 0a Stage 0 creates `docs/tollgate/<date>-tollgate.md`. No kickoff is handed over for a BLOCKED step.
- Guide pre-probe 2026-12-03 (informational, NOT the report): git OK · gh OK (Dotman-Bei) · claude-in-chrome responding in the guide session · node v22.23.4 · pnpm 10.33.0 · rustc/cargo 1.99.0 · Windows-side anchor-cli 0.30.1 (stale; ignore) · Windows-side `solana` MISSING (expected). **WSL Ubuntu-24.04: solana-cli 3.1.9 (Agave), cargo-build-sbf 3.1.9, platform-tools v1.52, anchor 1.0.2 via avm, node v24.22.3.** Disk: 52 GB free.
- Known gotcha (from Blitz v10): Agave 3.1.10 is also installed in WSL; a bare `anchor --version` outside a workspace pinned with `solana_version` can flip the active Agave to 3.1.10. Probe Anchor as `~/.avm/bin/anchor-1.0.2 --version` or from inside the program dir; fix with `agave-install init 3.1.9`.
- Verdicts: pending (0a Stage 0).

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
| 0a | pending | `docs/resources/<date>-perps-prediction-markets/` + tollgate | — | opus · high |
| 0 | pending | `docs/idea-forge/*-brief.md` | — | opus · max |
| 1 | pending | spec + plans + manifest | — | opus · xhigh |
| 3 preflight | pending | `docs/gates/*-gate-ledger.md` | — | sonnet · high |
| 2 | pending | built tasks | — | opus · high |
| 2.5 | pending | `docs/demo/` | — | sonnet · high |
| 3 closing | pending | ledger + submission | — | opus · high |

Guide seat: claude-sonnet-5-5, effort high (attested by the user's session settings).

## Next action
User opens a new chat tab in VS Code on the project repo, sets opus · high, pastes the Step 0a kickoff.

## Open blockers
- None yet. Watch: where pm-AMM is deployed (devnet vs mainnet) and whether mainnet funds are needed. Mainnet spend is a human-only action, and the user's call.
