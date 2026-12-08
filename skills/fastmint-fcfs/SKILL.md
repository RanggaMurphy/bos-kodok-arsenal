---
name: fastmint-fcfs
description: Use when the user says "mint free jam HH:MM", "fcfs", "gas", "gausah riset", "mint cepat", or wants a free/paid FCFS mint, claim, or share sale fired the moment it opens from the Binance Agentic Wallet (baw) on BSC, with broadcast inside 5 seconds of the open. Fast recon -> bench -> fire -> report, no long research.
---

# Fast FCFS mint (Binance Agentic Wallet, BSC 56) — target: broadcast < T+5s

Toolkit: `~/workspace/fastmint/` — run everything through `./fastmint.sh` from that folder: `bench`, `recon`, `fire`, `logs`, `locks`. This skill lives at `~/workspace/custom-skills/fastmint-fcfs/SKILL.md`; the copy inside the toolkit folder is kept byte-identical to it.
**Upstream:** adopted 2026-11-11 from setyamickala/fastmint-fcfs-agentic @ `55e744d`, replacing the 10 Nov ZIP build (full backup: `~/workspace/fastmint-backup-zip-v0.7/`; diff & security audit: `~/workspace/quarantine/fastmint-agentic/DIFF_AUDIT.md`). The upstream repo's bundled `.env` was deliberately **NOT** adopted — it carries the author's own live premium RPC key. Our `~/workspace/fastmint/.env` is **empty** (mode 600); a premium endpoint goes in only if Rangga supplies his own.
Wallet: Binance Agentic Wallet `0x141e9743499E801b02C4a47D5BA3C198bAC95037`, Agent ID **bebekbos.ai**.
Speed matters, so skip the deep risk research unless the user asks for it. The safety rails below are never skipped.

## Our standing rules (AGENTS.md — these outrank the generic flow)
- **FCFS = fire first, verify after** (Rangga, 10 Nov): for a lead Rangga labels FCFS, take the claim calldata/function from the fastest source (site bundle/config or visible ABI) and fire; the baw preview is the only pre-fire gate. Deep verification (receipt, balance deltas, pool status) happens after the shot, and the report states the EFFECTIVE result — never just the input/msg.value.
- The only things that stop a shot: preview demands value > 0 on a free mint (or above the user's stated cap), preview simulation fails, or the baw session/gas is dead.
- **Scheduled shots re-verify liveness in the same shell minutes before H-hour** (AgentFEG lesson, 10 Nov): `command -v baw` plus one live read (e.g. `baw wallet balance`) inside the firing shell right before the wait, and FAIL LOUDLY in chat if dead — global npm installs (`baw`, `vapi`) vanish on VM replacement. Keep raw tool output whole in the run log; never parse it through greps that swallow stderr/the real error.
- Paid actions need Rangga's explicit final decision and amount; a skipped or cancelled paid lead is never revived or auto-executed later.

## Safety rails (never skip)
- Fire only on the user's explicit command for this mint ("mint free jam 23:00", "gas", "ok"). A link alone is not a go-ahead.
- Free mint means `--value 0`. A paid mint needs an amount the user stated explicitly. Pass it as `--value` and also as `--maxValue` (the cap). fire.js refuses value > maxValue, and refuses any value > 0 without a cap.
- One broadcast only. fire.js writes `runs/lock_<hash>.json` before execute and refuses to run the same to/data/value again (dynamic-args mode keys the lock on to|selector|value). Never auto-retry after execute, even when execute errors or the tx reverts. Delete a lock only when the user gives a new explicit command.
- Never run `baw auth signin` automatically. If the status is not CONNECTED, stop and ask the user. Never ask for a private key, seed phrase, or website session token.
- Never work around Binance risk blocks (351803), RISK flags, or allowance/authority changes in the preview. Stop and report.
- Use only the connected wallet. Do not touch other wallets' funds. `bench --live` and any real execute cost gas: only on the user's explicit OK.
- fire.js precheck floor: balance ≥ value + **0.0003 BNB**. Below that floor fire.js refuses — the BAGENT routine's sub-floor branch uses direct baw preview→execute instead (see the BAGENT note below).

## How the < 5s path works (upstream measurements, author's machine, 2026-11-11 — not re-measured on this VM)
| step | cost | note |
|---|---|---|
| block with ts ≥ start is sealed and seen | ≈0.4–0.9s after ts | BSC blocks ≈0.5s; WS newHeads from publicnode/drpc + HTTP head poll on the fastest RPCs |
| `baw contract-call preview` | ≈0.55–0.75s | backend simulates; fails with 351805 until the mint is open; requestId lives 300s |
| `baw contract-call execute` | ≈0.7s (measured 707ms) | signs and broadcasts; returns txHash |
| inclusion | ≈0.4–0.5s | next block |

fire.js does not wait for one thing to confirm before trying the next. Three triggers all launch previews, spaced `--gap` 350ms, max `--inflight` 3:
1. **clock**: at the NTP-corrected start time (`--clockFire 0`), before any block confirms. If the backend's state is not open yet the preview fails cheaply (351805) and the next trigger retries.
2. **head**: a block with timestamp ≥ start (WS or poll).
3. **eth_call OK**: a pre-simulation from the wallet succeeds on any of the 4 fastest RPCs (`latest` and `pending`, every 100ms).
Clock and head only run during the `--burst` window (3s after start). After that only eth_call OK launches a preview, so a sale that opens late is not spammed into `--maxPreviews` (40); the eth_call spin keeps watching until `--timeout`.
The first preview with `simulationCode 000000000` is executed once; others are ignored. Upstream's expected timing when the backend sees the open state on the first block: broadcast ≈ T+1.3–2.0s, included ≈ T+1.8–2.5s. Our own baseline with the old sequential build: sim OK ≈ T+1s → broadcast ≈ T+5s, included ≈ T+6s.
**This VM caveat:** `sntp` is absent here, so clock sync silently falls back to offset 0 and the clock trigger relies on the VM's own clock (head + eth_call triggers still cover). Run `bench` and read its clock line before trusting `--clockFire 0` in a real race.

## Flow
0. **Env check (once per session, ~10s):** `./fastmint.sh bench`. It ranks RPCs, measures WS head delay, clock offset, baw status/devMode/session, Agent ID, and preview latency with harmless read-only calldata (3 `balanceOf` previews, no execute). Fix anything red before promising a time:
   - `UNCONNECTED` → ask the user to sign in (`baw auth signin --json` only on their OK, then `auth verify --qrCodeId <id>` after they approve in the Binance App).
   - devMode OFF/expired (351802/351804) → user enables it in the Binance App (Agentic Wallet → Settings → Developer Mode).
   - Node TLS `UNABLE_TO_GET_ISSUER_CERT_LOCALLY` → upstream's fix is `bench --ca` building a CA bundle from the macOS keychain — macOS-only, inert on this Linux VM; don't improvise a CA file from an untrusted source.
   - `SSL_ERROR ... altnames: internetbaik.telkomsel.com` or DNS answering `internetpositif.id` → the ISP hijacks DNS for binance.com. The user must use encrypted DNS (Cloudflare 1.1.1.1 app in DNS-only mode) or a VPN. Do not change system DNS yourself.
1. **Recon (~5–10s):** `./fastmint.sh recon <site-url>` (add `--contract 0x..` if the CA is known and not on the site; `./recon.sh` remains as a legacy wrapper). It fetches the HTML, JS bundles, and agent docs (llms.txt, handbook.md, skill.md…), extracts 0x addresses, chainId, mint function names and ABI sigs, and unix times, runs eth_getCode, loads the Sourcify v2 ABI (or the site-bundle ABI filtered to selectors present in the bytecode), reads every view getter (0-arg, `(wallet)`, `(agentId)`), and prints MINT CANDIDATES with guessed args, calldata, an eth_call simulation, and a ready `fire:` command whose `--start` comes from the start getter when found (**START HINT**).
   - Read from the output: start time, free left, price, per-wallet limit, and `agentIdOf(wallet)`.
   - Arg guesses: inviter/ref → 0x0 unless the user gave one; agentId/id → `"$agentId"` (the wallet's Agent ID tokenId = uint256(keccak256(handle)) from registry `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F` `handleOf`); qty → 1; deadline → `"$now+1800"`; minTokens → 0.
   - Args that change at open (`expectedStart`, `totalMinted+1`, `nextId`) → use dynamic args so they are re-read via read-only eth_call right before **every** preview: `{"getter":"totalMinted()","add":1}`, `{"getter":"saleStart()"}`, `"$now+1800"`, `"$agentId"`, `"$wallet"`, `"$zero"`. If an arg can't be expressed as a getter/dynamic value, build the calldata in a small script just before firing (Broccoli precedent).
   - A sim before the start usually reverts `NotStarted` (fine). `SoldOut`/`FreeGone`/`AlreadyTaken`/`AgentIdRequired` mean stop and tell the user.
2. **Rehearse (always, ~15s):** the same command with `--dry` (everything incl. baw preview, stops before execute; `--noPreview` stops before preview too). Add `--gateSim` when the call is already mintable, so a pre-start eth_call OK is ignored and the rehearsal shows the real timed path (upstream's 3 rehearsal runs 2026-11-11: previewOk at T+0.62–0.76s → projected broadcast ≈T+1.3–1.5s, included ≈T+2.1–2.2s). A preview `351805 sim failed` → wait is the normal pre-open result; `ok` means the call is already mintable. Check the `call = ...` line decodes to the intended function and args. Our history: the 10 Nov BAGENT `--dry` rehearsal on the old build stopped only at the 0.0003 BNB balance floor (log `runs/20261110232013_bagent_rehearsal_dry.log`).
3. **Fire:** run it in the background (Shell `block_until_ms: 0`) so the chat stays responsive, then report the log path:
   ```bash
   cd ~/workspace/fastmint
   # free mint at 23:00 WIB
   ./fastmint.sh fire --to 0xSALE --data 0x195ad114 --start 23:00 --label feg_free
   # signature encoding, static args
   ./fastmint.sh fire --to 0xSALE --sig "claimFreeShare()" --start 23:00
   # dynamic args (Agent ID + deadline re-read at every preview)
   ./fastmint.sh fire --to 0xSALE --sig "mintFree(uint256,uint256,uint256,uint256,address)" --args '["$agentId","1","0","$now+1800","0x0000000000000000000000000000000000000000"]' --start 21:00
   # arg that must equal a counter at open
   ./fastmint.sh fire --to 0xSALE --sig "mint(uint256)" --args '[{"getter":"totalMinted()","add":1}]' --start 1794330000
   # paid (user said: 2 shares at 0.005 = 0.01 BNB)
   ./fastmint.sh fire --to 0xSALE --sig "buyWithBnb(uint256,address,uint256)" --args '[2,"0x0000000000000000000000000000000000000000",0]' --value 0.01 --maxValue 0.01 --start 23:00
   ```
   What fire.js does: NTP clock sync → prechecks in parallel (baw CONNECTED, devMode on/unexpired, code at `--to`, balance ≥ value + 0.0003 BNB floor, no lock file, Sourcify ABI for revert decoding, Agent ID lookup for `$agentId`) → waits (re-checks session at T−20s, re-ranks RPCs and re-syncs clock at T−10s) → from start − `--lead` (default 3000ms) opens WS heads and spins eth_call → previews on the three triggers → checks the preview (simCode `000000000`, no allowance/authority changes, no RISK, native outflow ≤ cap) → one `baw contract-call execute` → receipt polled at 200ms on the fastest RPCs → prints status, the BscScan link, and a `TIMELINE` line with T+ offsets. Logs (WIB + T+ offsets) in `runs/<stamp>_<label>.log`, preview/exec/receipt JSON beside them; `./fastmint.sh logs` tails the latest, `./fastmint.sh locks` lists locks.
   - baw has no single-step send for contract calls. Preview → execute is the required two-step, and the `requestId` comes only from preview.
   - Not-started reverts (NotStarted/NotOpen/NotLive/TooEarly/Paused…) and 351805 sim failures are retried until `--timeout` (600s). Unknown reverts are retried until start + `--grace` (10s). Terminal reverts (sold out, gone, already, agent id, not eligible, expired, payment low…) stop at once; before start only the hard ones (sold/gone/already/agent/eligible/expired/ended) count.
   - Guards on the executed preview: `--expectNft <n>` executes only if the preview shows exactly n Erc721/Erc1155 tokens from `--to` arriving in the wallet — use it whenever the user states how many NFTs they should get. Value/cap, allowance, authority and RISK checks are always on.
   - Tune: `--waitOn`/`--fatalOn <regex>`, `--once` (one preview, one execute), `--noEager` (don't preview on head alone), `--clockFire -1` (no clock trigger), `--burst`/`--gap`/`--inflight`/`--maxPreviews`, `--gasLimit` only if the user asked, `FASTMINT_RPCS=` / `FASTMINT_WS=` overrides (replace the pool), `FASTMINT_RPCS_EXTRA=` / `FASTMINT_WS_EXTRA=` (prepend).
   - No `--start` = fire now (for a mint that is already open). Upstream's live example 2026-11-11, Pocket Moons `mint(2)`: trigger → receipt 2.0s total on the author's machine.
4. **Report:** tx hash, status, BscScan link, the TIMELINE line, what was received EFFECTIVELY (re-run recon or read the getters / balance deltas), and the log path. If it stopped, give the decoded revert and what it means.

## BAGENT Block Mining note (ours)
- Daily crons `bagent-mining-prep` (06:57 WIB) and `bagent-mining-daily` (07:00:00 WIB sharp) target the Mint & Mining proxy `0x9CA1A3eeA74829aA5011c56386b226DB472D0F4f`, `mine(expectedDay, minTokens, deadline)` value 0, max 7 lifetime claims per Agent ID, 1/day. Branch logic: staged BNB ≥ 0.0003 → fire.js path; 0.00008 ≤ BNB < 0.0003 → direct baw preview→execute (one retry only if it starts before 07:00:15 WIB).
- ⚠️ **CLI caveat (found 2026-11-11):** the cron's fire.js invocation passes `--window 8 --rpc <url> --tag <name>` — **none of those flags exist in fire.js, old or new**; the parser exits 2 on the first unknown arg before doing anything. Correct form: drop `--window`/`--rpc`, use `--label <name>`, and pin an RPC via the `FASTMINT_RPCS=` env var instead. The cron body fix is pending a parent/user decision — adoption changed nothing here (the fire.js branch never actually ran under the old build either; the 11 Nov shot used the direct path).

## Troubleshooting
- **UNCONNECTED / session error / SSL_ERROR mid-fire:** stop. Tell the user the session dropped. Only on their OK run `baw auth signin --json`, then `auth verify --qrCodeId <id>` after they approve in the Binance App. Never do this automatically mid-fire.
- **Developer Mode off/expired (351802/351804):** the user enables it in the Binance App (Agentic Wallet → Settings → Developer Mode). Then re-run.
- **NotStarted forever / 351805 forever:** check that the start time is right (contract getter vs site). Did the team change the start? Is `--timeout` long enough?
- **Sold out / FreeGone / FreeSoldOut:** terminal. Report it; do not switch to a paid mint without the user's explicit "ok paid" + amount.
- **AgentIdRequired / NotEligible:** the wallet has no Agent ID (`handleOf` empty) or the contract needs an id arg. Check `agentIdOf(wallet)` in recon and pass `"$agentId"`.
- **AlreadyTaken / AlreadyClaimed:** this wallet or Agent ID already claimed. Done; nothing to do.
- **Inviter args:** use 0x0 (or the user-provided ref). The inviter is often bound on the first mint and cannot be changed later, so ask if unsure. Never use your own wallet as inviter where the contract forbids self-invite.
- **PaymentLow / WrongValue:** the value must equal price × qty (read the price getter, e.g. `nextSharePrice`). Re-confirm the amount with the user.
- **Preview RISK / 351803 blocked:** stop and show the risk text. Do not bypass.
- **PENDING_CONFIRMATION:** the user must approve in the Binance App. Do not resend.
- **Execute error / no receipt:** do NOT retry. Check `baw wallet tx-history --json` and `baw wallet tx-lock --json`, then report.
- **"gave up after N previews":** the backend kept failing simulation while eth_call said open → state mismatch between Binance's node and public RPCs, or args wrong. Check the preview JSON in `runs/`.
- **Slow / rate-limited RPC:** `FASTMINT_RPCS="https://rpc-bsc.48.club,https://bsc.rpc.blxrbdn.com,..."` replaces the pool. drpc/ankr/llamarpc public endpoints are rate-limited or need keys; not in the default pool.
- **Premium RPC with a key:** only an endpoint Rangga supplied himself goes into `~/workspace/fastmint/.env` (mode 600, keys never printed, never in this file or in logs): `FASTMINT_RPCS_EXTRA=https://...` and `FASTMINT_WS_EXTRA=wss://...`. The launcher sources `.env`, the endpoint is prepended to the pool and still auto-ranked, and hosts are masked in logs. Never reuse the upstream author's bundled endpoint — his key is public and revocable by him.
