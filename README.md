# ⚡ Panoptic Hedger Bot

Autonomous delta-hedging bot for [Panoptic](https://panoptic.xyz) v2 pools. It
watches the net delta of the option positions held in a Gnosis Safe and, when the
delta drifts past a threshold, mints/burns **hedge loans** to bring the portfolio
back toward delta-neutral — all through a [Zodiac Roles v2](https://github.com/gnosisguild/zodiac-modifier-roles)
modifier scoped so the bot can *only* touch loans, never the user's options.

The bot re-derives position state from on-chain data on every startup. The trusted
`lastDeltaHedgeAt` cadence checkpoint used by timed hedging is persisted and
restored across startup, so timed hedges do not fire early after a restart.

## What it does

Every cycle the bot:

1. Reads a price signal (the pool tick, a CEX mid, or an external Uniswap pool).
2. Computes the net delta of the Safe's Panoptic positions.
3. Plans a hedge when drift exceeds `DELTA_THRESHOLD_BPS`, or—when explicitly
   enabled—the timed interval is due and drift exceeds its smaller inner band.
   It mints or burns the loan legs needed to return toward delta-neutral and
   consolidates fragmented hedge slots above `MAX_HEDGE_SLOTS`.
4. Submits that plan to `PanopticPool.dispatch` **through the Zodiac Roles
   modifier**, which permits loan-only actions and rejects anything else.

Live trading is gated behind an explicit activation step (see below), and the
loop refuses to send anything until then.

## Key features

**Supported and hardened:** loan-only hedging · in-pool execution venue ·
Ethereum mainnet · `pool-tick` or CEX price signal · a single Safe + pool per
instance · passphrase-encrypted keystore · Telegram monitoring via
[@panopticMonitorBot](https://t.me/panopticMonitorBot) · durable transaction
journal + single-writer lease.

**Experimental** (labelled below and in `.env.advanced.example`, not as hardened
as the core): the `uniswap-pool` price signal and the extra à-la-carte Zodiac
keeper roles (`deleverager`, `maintenance`, `roller`, `size-adjuster`).

## Requirements

- Node.js `>=20 <23`
- pnpm (via Corepack: `corepack enable`)
- An RPC URL for the target chain (HTTPS required for remote endpoints; plain
  HTTP is accepted only for a loopback development fork)

## Getting started

### Quick start: `pnpm onboard`

The turnkey path. `pnpm onboard` is an interactive wizard that prompts for only
the essentials (RPC, pool, deployer key, bot key), **auto-derives** everything
else, **deploys a fresh Safe + Roles modifier**, **verifies the loan-only
security boundary on-chain**, and writes a complete `.env`.

```bash
# From the repo root
corepack enable
pnpm install

pnpm onboard            # prompts, deploys Safe + Roles, verifies scope, writes .env
```

The wizard asks for:

- **Target chain** — pick from the supported list (Ethereum mainnet) or enter a
  chain id manually (then supply Safe/Zodiac addresses via env).
- **RPC_URL** — validated against the selected chain id.
- **POOL_ADDRESS** — the PanopticPool; token pair, decimals, collateral
  trackers, pool id, and a suggested `ASSET_INDEX` are read from it.
- **Safe setup** — choose how you get a scoped Safe:
  - **Deploy a new Safe** (recommended) — provide your own wallet address
    (Ledger / MetaMask / Rabby) as the **owner**; the **bot itself** deploys the
    Safe + Roles, pays the gas, then hands ownership to you via `swapOwner` and
    keeps only its loan-only role. If the bot key is ever compromised, the
    attacker can only mint/burn loans; the owner wallet can still burn positions,
    withdraw, and redeploy.
  - **Use an existing Safe you control** — for adding a new pool to an existing
    hedger, or bringing a clean self-generated Safe. Provide `SAFE_ADDRESS` (and
    an existing `ROLES_MODIFIER_ADDRESS` + `ROLE_KEY` when adding a pool; leave
    the modifier blank to have the bot deploy one). Because your Safe owner is a
    hardware/multisig wallet, the wizard writes the exact enable/scope
    transactions to an importable `safe-onboarding-<modifier>.json` batch for
    you to review, simulate, approve, and execute in Safe Transaction Builder,
    then polls on-chain until the loan-only boundary is live. Roles scoping is
    additive, so adding a pool never un-scopes the others.
- **Bot signer** — generate a fresh key, import one, or reuse an existing
  owner-only `bot-keystore.json` without entering the plaintext key or rewriting
  the file. Generation uses the OS CSPRNG (`randomBytes`), which is sufficient on
  its own; you can optionally fold in your own extra entropy (mixed via
  keccak256, so it can only add to the RNG). New or imported keys can be stored
  in a **passphrase-encrypted keystore** (recommended — no plaintext at rest) or
  plaintext in `.env`.
- Optional: rehedge threshold and `DRY_RUN`.
- Optional: **vanity Safe address** — the Safe is a CREATE2 proxy whose address
  is fixed by the deploy salt, so the wizard can search salts locally (no chain
  writes) for an address starting with a hex prefix you choose. Each extra hex
  character makes the search ~16× slower; 3–5 characters is near-instant.

**Telegram notifications** are optional and set up out of the wizard. The
recommended path is the standalone **[@panopticMonitorBot](https://t.me/panopticMonitorBot)**
(the read-only monitor in `apps/panoptic-monitor-bot`): open a chat with it and
send `/monitor <SAFE_ADDRESS>` to follow your hedger's Safe — you'll get alerts
on its confirmed on-chain activity, plus `/positions` and `/greeks` on demand. No
bot token or `.env` change is needed on the hedger side.

Nothing is written to `.env` until the Safe + Roles are deployed **and** the
loan-only scope is verified (bot can dispatch a width=0 loan, cannot dispatch a
width>0 option). Re-run with `pnpm onboard --force` to overwrite an existing
`.env` (deploys a new Safe).

Running `pnpm onboard` with an existing configuration starts guided repair. It
keeps the Safe and bot key, disables live execution, identifies unexpected
Roles members/targets/functions, and offers to replace a stale or shared
modifier with a dedicated one. The generated Safe batch enables the replacement
and disables the old modifier atomically. Interrupted onboarding is detected
and offered for continuation automatically.

To retune strategy parameters without touching permissions, run `pnpm tune`:
it re-prompts the strategy/gas/cadence knobs (hard/timed delta thresholds,
timed interval, delta offset, slippage, margin reserve, fee caps, poll interval, SFPM savings threshold, deleverage
tunables) with the current values as defaults, validates the result, and
patches `.env` in place. Nothing on-chain changes, but the strategy fingerprint
changes: inspect the new plan and run `pnpm activate` before the next live start.
Never edit the activation marker directly. Permission changes
(adding the SFPM venue or deleverager role) still go through `pnpm onboard`.

> First run against an **anvil/Tenderly fork** to rehearse end-to-end with no
> real transactions.

### Add the off-venue SFPM swap to an existing Safe

Fresh `pnpm onboard` deployments install the complete SFPM permission and
approval surface only after explicit opt-in. The generated `.env` records
`SFPM_SWAP_PROVISIONED=true` and leaves `SFPM_SWAP_ENABLED=false` until you
validate it.

For a Safe/Role configuration created before SFPM support—or one deliberately
started without it—use the idempotent migration command:

```bash
# Keep the bot stopped/deactivated while changing its authorization.
pnpm deactivate

# Writes clean Safe Transaction Builder JSON to the file. It sends nothing.
# Review instructions and the exact .env block are printed separately to stderr.
pnpm migrate:sfpm-venue > sfpm-venue-migration.json
```

The generated Safe batch installs the reviewed CompatibilityFallbackHandler
when the Safe has none, registers the MultiSend unwrapper, scopes SFPM
`multicall`, both collateral trackers' solvency-aware withdraw/deposit calls,
WETH wrap/unwrap when required, and sets the necessary maximum token approvals.
It is safe to generate again: the Roles calls and approvals are idempotent. An
existing nonzero fallback handler is preserved only if it demonstrably accepts
the SFPM ERC-1155 callback; otherwise the command stops instead of replacing a
custom handler silently.

Then:

1. Import `sfpm-venue-migration.json` into Safe Transaction Builder.
2. Inspect and simulate every call, collect the Safe's normal threshold
   approvals, and execute the batch.
3. After it confirms, copy the exact SFPM `.env` block printed by the command.
4. Run `pnpm run doctor`, keep `DRY_RUN=true`, and run
   `pnpm inspect:hedge`.
5. Run `pnpm activate` again before returning to live trading.

The command derives the venue, collateral trackers, pool ID, adapters, WETH,
and approval paths from the reviewed deployment registry and live pool
metadata; no Safe-owner key is accepted or handled.

The off-venue route is v3-only. It is deliberately not advertised for v4:
PoolManager-held balances need a separate custody, accounting, and authorization
design.

Loose collateral held by the Safe is part of portfolio exposure. On a native
side, ETH and WETH are combined. Off-venue swaps consume loose balances before
withdrawing the remainder from the input CollateralTracker, and no-action cycles
periodically sweep loose balances back into the trackers. The bot reports loose
balances as economic collateral, but protocol liquidation margin remains only
what the CollateralTrackers recognize until the redeposit transaction confirms.

For simple OPEN/GROW adjustments, owned input collateral is used before the bot
opens more persistent debt. If the Safe/CollateralTracker already has the
numeraire needed to buy the asset—or asset inventory that can be sold—the bot
swaps up to the required amount directly. In-pool this is one atomic
temporary-loan dispatch (`swapAtMint=false` mint followed by a
`swapAtMint=true` burn) whose final position list is unchanged. Off-venue it is
one atomic SFPM withdrawal/swap/deposit. Partial inventory is consumed first and
the next pinned cycle replans the residual. Every balance-first swap retains a
rounded-up 50bps reserve of the sold token for streamia (streaming premium) and commissions; a
positive dust balance therefore never rounds down to a zero reserve.

The two-transaction off-venue loan fallback remains restart-safe: after its
no-swap loan dispatch confirms, a durable exact-input obligation blocks all new
planning until the swap confirms. A failed tx2 therefore never causes another
loan to be minted; recovery uses loose Safe input first and otherwise withdraws
the input left in the CollateralTracker by tx1.

### Run the bot (two-stage go-live)

Live trading is deliberately gated: `pnpm start` **forces dry-run** until you
`pnpm activate`, so nobody goes live by flipping one env var.

```bash
pnpm start               # full loop; runs in dry-run until activated
pnpm activate            # guided preflight + inspection + route choice + live confirmation
pnpm start               # now trades live
pnpm status              # operator snapshot: running, mode, positions, delta, last poll/hedge
pnpm health              # machine-readable readiness; non-zero unless healthy and ready
pnpm deactivate          # emergency local kill marker; restart cannot trade until re-activated
```

(`pnpm doctor` is an alias for `pnpm preflight`; invoke it as `pnpm run doctor`
because `doctor` is also a built-in pnpm command.)

### Manual path

Prefer to wire everything yourself, or targeting a chain the wizard doesn't
list? Copy `.env.example` to `.env` and fill it in (minimum for a dry run:
`CHAIN_ID, RPC_URL, POOL_ADDRESS, SAFE_ADDRESS, ROLES_MODIFIER_ADDRESS,
ROLE_KEY, BOT_PRIVATE_KEY`), deploying the Safe + Roles out of the wizard first —
see [Deployment](#deployment-safe--roles) below.

### Development

```bash
pnpm typecheck   # type-check with tsconfig.build.json
pnpm lint        # eslint (max-warnings=0)
pnpm lint:fix    # eslint --fix
pnpm test        # vitest unit tests
```

## Configuration

All configuration is via environment variables (validated with Zod at startup;
a missing or malformed required var stops the bot immediately). `pnpm onboard`
generates a complete `.env` for you; this table is the reference for the values
it writes (and for the manual path). The full annotated list lives in
[`.env.example`](./.env.example); the essentials:

| Variable | Required | Description |
|----------|----------|-------------|
| `CHAIN_ID` | ✅ | Target chain id (e.g. `1` for mainnet) |
| `RPC_URL` | ✅ | RPC endpoint for reads, gas estimation, and dispatch |
| `RPC_URL_FALLBACK` | | Optional but strongly recommended independent RPC endpoint. Recovery requires every configured provider to report every replacement absent in two observations at distinct block heights; equivalent primary/fallback URLs degrade safely to single-RPC mode. |
| `POOL_ADDRESS` | ✅ | Panoptic pool holding the options + hedge loans |
| `SAFE_ADDRESS` | ✅ | Gnosis Safe (deployed via the wizard or `deploy:safe-roles`) |
| `ROLES_MODIFIER_ADDRESS` | ✅ | Zodiac Roles v2 modifier enabled on the Safe |
| `ROLE_KEY` | ✅ | bytes32 role key assigned to the bot EOA |
| `BOT_PRIVATE_KEY` | ✅¹ | Bot signer key (raw hex) — **the only runtime secret** |
| `BOT_KEYSTORE_PATH` | ✅¹ | …or a passphrase-encrypted v3 keystore instead of a raw key |
| `BOT_KEYSTORE_PASSPHRASE` | | Keystore passphrase for unattended restart (else prompted at start) |
| `BOT_KEYSTORE_PASSPHRASE_FILE` | | Preferred owner-only passphrase secret file; mutually exclusive with the environment value |
| `ASSET_INDEX` | | Which token is the sizing asset: `0` or `1` |
| `DELTA_THRESHOLD_BPS` | | Rehedge trigger, default `200` (2%) |
| `TIMED_HEDGE_INTERVAL_MS` | | Optional timed rehedge cadence; `0` disables (default), enabled range 5 minutes–7 days and must be at least the poll interval |
| `TIMED_HEDGE_MIN_DRIFT_BPS` | | Timed trigger's inner drift band, default `100`; when enabled it must be positive and below `DELTA_THRESHOLD_BPS` |
| `MAX_HEDGE_SLOTS` | | Consolidate hedge loans above this count, default `4` |
| `SLIPPAGE_BPS` | | Hedge swap slippage tolerance, default `100` (±100 ticks for in-pool loans) |
| `HEDGE_WALLET_BALANCES` | | `true` includes loose assets held directly by the Safe in hedge delta; default `false` excludes them. |
| `PRICE_SIGNAL_SOURCE` | | `pool-tick` \| `cex` (supported); `uniswap-pool` (experimental) |
| `HEDGE_VENUE` | | `in-pool` (the only supported execution venue) |
| `POLL_INTERVAL_MS` | | Full account reconciliation interval, default `300000`, minimum `5000`, with no configured maximum; pool price and relevant account events are monitored every 12 seconds between reconciliations |
| `ORACLE_POKE_ENABLED` | | Opt-in SafeMode recovery. The keeper reads the attached RiskEngine's live thresholds and EMA periods, diagnoses its predicates from `getOracleTicks()`, and checks the result against authoritative `isSafeMode()`. Median divergence uses consecutive epochs, other causes follow their deployed EMA cadence, and guardian-locked pools are not poked. Live use is activation-bound; default `false`. |
| `SAFE_RELAY_ENABLED` | | Gas-less owner transactions. Every 15 seconds the keeper checks the Safe Transaction Service for a transaction at the Safe's current nonce that owners have signed up to the on-chain threshold, simulates it, and executes it from the keeper EOA (the keeper pays the gas). Owners choose **Sign**, not **Execute**, in Safe{Wallet}. It skips conflicting candidates, Safe gas refunds (`gasPrice`/`safeTxGas` ≠ 0), contract signatures, transactions over 3M gas, and anything that would make the bot an owner or module. Set during `pnpm onboard` or `pnpm tune`; live use is activation-bound; default `false`. |
| `DRY_RUN` | | `true` simulates via `eth_call`; live also requires `pnpm activate` |
| `UNISWAP_LP_OWNER` | | Extra address (besides the Safe) holding plain Uniswap v3/v4 LP positions on this pool's pair; scanned alongside the Safe — see [Hedging Uniswap LP positions](#hedging-uniswap-lp-positions). |
| `HEDGE_INCLUDE_LP` | | `true` folds same-pair Uniswap LP delta into the hedge (only while the LP subgraph is fresh); default `false` = observe-only. |
| `LP_SUBGRAPH_URL` | | LP-positions source (defaults to the mainnet LP indexer; a Goldsky LP subgraph URL also works). |
| `LP_SUBGRAPH_MAX_LAG_BLOCKS` | | Max blocks the LP subgraph may lag chain head before LP delta is ignored, default `50`. |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | | Legacy built-in alerting (set both to enable). Prefer [@panopticMonitorBot](https://t.me/panopticMonitorBot) instead — see Getting started. |

¹ Provide **exactly one** bot key source: `BOT_PRIVATE_KEY` (raw hex, plaintext
at rest) **or** `BOT_KEYSTORE_PATH` (a geth-style passphrase-encrypted keystore,
decrypted at startup — no plaintext at rest). `pnpm onboard` can generate the
keystore for you. If a keystore is used and neither non-interactive passphrase
source is set, the bot prompts at startup.

The CEX signal variables (`CEX_*`) are core. The experimental `uniswap-pool`
signal variables (`UNISWAP_SIGNAL_*`) live in `.env.advanced.example`.

## Hedging Uniswap LP positions

If you also run plain Uniswap v3/v4 LP positions on the **same token pair** as
this Panoptic pool, that concentrated-liquidity delta is real directional
exposure. The hedger can fold it into the delta it neutralizes each cycle, so it
hedges the combined Panoptic + LP book.

**Which positions:** every LP position on the Panoptic pool's exact token pair
(any fee tier, v3 or v4) owned by the **Safe** and — if set — the extra
`UNISWAP_LP_OWNER` address. Positions on other pairs are ignored (they can't be
neutralized by an in-pool hedge). Each is priced at the pool's current tick via
the SDK's concentrated-liquidity delta (`getLpGreeks`).

**Data source:** LP positions are read from the Panoptic LP indexer
(`LP_SUBGRAPH_URL`, which serves the LP subgraph's GraphQL dialect) — one
GraphQL query per owner per cycle, no extra RPC. The
same data powers [@panopticMonitorBot](https://t.me/panopticMonitorBot)'s
`/greeks` (send `/monitor <address>` there to eyeball Δ/Γ/value first).

**Two safety gates (both must pass for LP delta to be applied):**

1. **`HEDGE_INCLUDE_LP` (default `false`).** While off, the LP delta is computed
   and logged (`lpDelta … observed, not applied`) but **not** added to `netDelta`
   — hedge behaviour is identical to not tracking LPs. Verify the reported
   `lpDelta` with `pnpm inspect:hedge` before turning it on.
2. **Subgraph freshness.** Each cycle the bot compares the LP subgraph's indexed
   head to chain head; if it lags by more than `LP_SUBGRAPH_MAX_LAG_BLOCKS`
   (default `50`) — e.g. while it is still backfilling — LP delta is forced to
   observe-only with a warning, so a stale index can't cause an over-hedge.

Enable it only once the LP subgraph is fully synced **and** you've confirmed the
`lpDelta` line in `pnpm inspect:hedge` matches your real LP exposure.

## 🔒 Security model

Two trust boundaries meet at the Safe. The bot's hot key is scoped to loans; the
owner keeps everything else.

```text
    ┌──────────────┐   execTransactionWithRole   ┌───────────────────┐
    │   Bot EOA    │ ──────────────────────────▶ │  Zodiac Roles v2  │
    │  (hot key)   │      scoped: loan-only      │      modifier     │
    └──────────────┘                             └─────────┬─────────┘
                                                           │ enabled module
                                                           ▼
    ┌──────────────┐                             ┌───────────────────┐   dispatch   ┌───────────────┐
    │   User EOA   │ ──────── owner ───────────▶ │    Gnosis Safe    │ ───────────▶ │  PanopticPool │
    │ (hardware /  │  buy options · burn ·       │  holds options +  │              └───────────────┘
    │   multisig)  │  withdraw · full control    │    hedge loans    │
    └──────────────┘                             └───────────────────┘

    ── loan-only path (bot can ONLY mint/burn hedge loans, never touch options)
    ── owner path     (user keeps full control: options, withdrawals, redeploy)
```

The deploy flow creates the Roles modifier owned by the deployer, scopes it, then
transfers its ownership to the Safe — so no standing EOA-only admin remains, and
role membership is thereafter changed by the **Safe**, not the bot host.

### How the Zodiac module works

The scope the bot deploys is defined in the SDK, not here: see
[`panoptic-sdk/src/zodiac`](https://github.com/panoptic-labs/panoptic-sdk/tree/main/src/zodiac)
(the loan-only policy lives in
[`roles/loanHedger.ts`](https://github.com/panoptic-labs/panoptic-sdk/blob/main/src/zodiac/roles/loanHedger.ts)).

The [Zodiac Roles Modifier v2](https://github.com/gnosisguild/zodiac-modifier-roles)
is a contract **enabled as a module on the Safe**. Once enabled, a module can ask
the Safe to execute arbitrary transactions — so the whole security story is: the
bot is *not* a Safe owner and *cannot* call the Safe directly; it can only ask the
Roles modifier, and the modifier only relays calls that match a **scope** attached
to the bot's role.

**1. The bot's only entry point.** The bot signs exactly one kind of transaction —
a call to the modifier's `execTransactionWithRole`:

```solidity
execTransactionWithRole(
  address to,          // must be the PanopticPool (target is scoped)
  uint256 value,       // 0
  bytes   data,        // abi.encodeWithSelector(dispatch.selector, ...)
  uint8   operation,   // 0 = CALL (DelegateCall is not permitted)
  bytes32 roleKey,     // the bot's ROLE_KEY
  bool    shouldRevert // bot always passes true, so a scope failure reverts loudly
)
```

The modifier looks up `roleKey`, checks `data` against that role's scope for
`(to, selector)`, and — only if every condition passes — calls the Safe's
`execTransactionFromModule`, which performs the actual `PanopticPool.dispatch`.
If anything fails the scope, the whole thing reverts and nothing reaches the Safe.

**2. What "loan-only" actually constrains.** `dispatch` takes six arguments:

```solidity
dispatch(
  uint256[]   positionIdList,       // arg0: the tokenIds actually minted/burned  ← CONSTRAINED
  uint256[]   finalPositionIdList,  // arg1: the account's resulting position set ← free
  uint128[]   positionSizes,        // arg2                                        ← free
  int24[3][]  tickAndSpreadLimits,  // arg3                                        ← free
  bool        usePremiaAsCollateral,// arg4                                        ← free
  uint32      builderCode           // arg5                                        ← free
)
```

The scope pins only **arg0**: *every* element of `positionIdList` must be a **pure
loan** — a Panoptic tokenId whose four per-leg `width` fields are all zero. A
`width == 0` leg is a loan/credit leg; any `width > 0` leg is an actual option.
So the bot can mint and burn loan legs but can never open or close an option.
`finalPositionIdList` is deliberately left unconstrained because it legitimately
lists the user's still-open options.

**3. How the width check is encoded.** A Panoptic tokenId packs four 48-bit legs
above a 64-bit pool id; each leg's 12-bit `width` sits at leg-offset 36
([`tokenIdMask.ts`](https://github.com/panoptic-labs/panoptic-sdk/blob/main/src/zodiac/tokenIdMask.ts)).
"All widths zero" is the bitmask:

```
tokenId & 0x…  (1-bits over all four width fields)  ==  0
```

Roles v2 expresses this with `Operator.Bitmask` conditions. One wrinkle: the four
width fields span tokenId bits 100–255, wider than a single 15-byte Bitmask
window, so the scope AND-s **two** windows (byte shifts `0` and `17`) that together
cover all four legs. The scope is a flat `ConditionFlat[]` tree (BFS order) built
by [`buildLoanOnlyDispatchConditions()`](https://github.com/panoptic-labs/panoptic-sdk/blob/main/src/zodiac/roles/loanHedger.ts)
in `@panoptic-eng/sdk/zodiac`:

```
Calldata(dispatch)                       // root
├─ arg0 positionIdList   ArrayEvery      // for EVERY element…
│   └─ element (tokenId) And
│       ├─ Bitmask window @shift 0   → widths in legs 1,2,3 == 0
│       └─ Bitmask window @shift 17  → width in leg 0       == 0
├─ arg1 finalPositionIdList  Pass        // unconstrained
├─ arg2 positionSizes        Pass
├─ arg3 tickAndSpreadLimits  Pass
├─ arg4 usePremiaAsCollateral Pass
└─ arg5 builderCode          Pass
```

**4. Worked example.** Say the bot wants to burn one loan leg and mint a larger
one to re-hedge. It builds `positionIdList = [oldLoanId, newLoanId]` where both
ids have `width = 0` on every leg, encodes `dispatch(...)`, wraps it in
`execTransactionWithRole(pool, 0, data, 0, ROLE_KEY, true)`, and signs. The
modifier walks arg0, confirms `oldLoanId & widthMask == 0` and
`newLoanId & widthMask == 0`, and relays it. If a stolen key instead tried to
sneak a `width = 5` option leg into `positionIdList`, the `Bitmask` condition on
that element is non-zero → the modifier reverts → the Safe never sees the call.

> Verify, don't trust the prose: the fork test `scripts/setup.fork.test.ts`
> asserts the live modifier **can** dispatch a width-0 loan and **cannot**
> dispatch anything with `width > 0`, and `pnpm onboard` re-runs that check
> before writing `.env`.

**5. Cross-pool hedges (MultiSend).** When a hedge needs collateral moved between
pools, the bot batches `[CT.withdraw, router.execute, CT.deposit]` through Safe
**MultiSend**, with a MultiSend unwrapper registered on the modifier so each inner
call is re-checked individually. Those inner scopes are tighter still — e.g.
`CT.withdraw` is pinned to `receiver == owner == Safe` so a compromised key cannot
pull collateral to an attacker address
([`buildWithdrawConditions` / `buildDepositConditions`](https://github.com/panoptic-labs/panoptic-sdk/blob/main/src/zodiac/roles/loanHedger.ts)
in the SDK).

> ⚠️ The wizard deploys a **width-zero loan-only** bot. It cannot dispatch
> width-positive options, but the current role does **not** enforce loan size,
> tick, spread, premia-collateral, or builder-code bounds. A stolen bot key can
> therefore cause severe economic loss, including collateral exhaustion or
> liquidation. Treat this profile as **unsuitable for live funds** until
> loan-shape/size/tick bounds are enforced by the role. Experimental swap
> executors are not part of the supported runtime.

### Emergency deleverager (optional)

By default, when the account is liquidatable the bot **skips and alerts** — it
cannot de-risk on its own. Enabling the deleverager lets the bot actively
force-close positions when the account is liquidatable or its **margin buffer** —
the SDK liquidation distance `(currentMargin − requiredMargin) / requiredMargin`,
account-level and cross-collateral — falls below a trigger:

1. **Stage 1** closes options first — through a second, **burn-only** role key
   held by the same bot EOA. Options are the risk/margin driver, so closing them
   is what actually de-risks. Candidates are ranked by the **simulated health
   impact of closing the option *and* rehedging the freed delta** (biggest-|delta|
   first — closing a large-delta option unwinds the most hedge loans), and the
   freed delta is **re-hedged in the same cycle** via the loan role so the
   now-oversized loans shrink immediately. Burning the loans first would instead
   strip the hedge and leave the book *more* exposed.
2. **Fallback:** if there are no options left to close and the account is still
   at risk, the bot burns its own hedge loans (loan role) to relieve margin.

This works **even while the pool is paused**: a paused (safe-mode) Panoptic pool
is burn/close-only, so the emergency force-close still lands. Only a rehedge that
would *mint* a loan is deferred while paused; loan-shrinking burns proceed.

The deleverager role can **only burn** (every `positionSizes` entry must be 0 —
a zero size can never mint, and the whole dispatch reverts otherwise). It
**cannot mint, cannot move funds, and cannot settle streamia**. Funds always stay
in the Safe. It is disabled by default; enable it with `DELEVERAGER_ENABLED=true`.

Provision it:

- **New deployment:** `pnpm onboard` asks whether to provision it (default no).
- **Existing deployment:** scope it onto your modifier and enable it in `.env`:
  ```bash
  ROLE=deleverager MEMBER=<bot-eoa> ACTION=provision \
  POOL_ADDRESS=0x… SAFE_ADDRESS=0x… ROLES_MODIFIER_ADDRESS=0x… \
  CHAIN_ID=1 pnpm manage-role > deleverager-proposal.json
  # import into the Safe UI, execute, then set DELEVERAGER_ENABLED=true and re-run `pnpm activate`
  ```

Tunables (schema defaults): `DELEVERAGE_TRIGGER_MARGIN_BPS=500` (act below a 5%
margin buffer — far below the `MIN_MARGIN_RESERVE_BPS` mint gate),
`DELEVERAGE_TARGET_MARGIN_BPS=1500` (hysteresis clear line),
`DELEVERAGE_SLIPPAGE_BPS=300` (wider burn band for ITM), `DELEVERAGE_COOLDOWN_MS=300000`.
`doctor`/`activate` verify the burn-only boundary on-chain when it is enabled.

> **Threat model note:** enabling the deleverager widens the bot key's blast
> radius from "mint/burn loans" to "burn any position." A compromised key could
> grief you by force-closing positions, but funds remain in the Safe (the role
> cannot withdraw or mint). Disable it (`DELEVERAGER_ENABLED=false`, and
> optionally revoke on-chain) if that trade-off isn't worth it for you.

### Other extra keeper roles (experimental)

The SDK also defines à-la-carte roles beyond loan-only and the deleverager —
`maintenance` (force-exercise / settle / liquidate third-party accounts — high
privilege), `roller`, and `size-adjuster`. This bot's runtime does **not**
exercise them, so `pnpm onboard` does not scope them and `pnpm manage-role
ACTION=provision` deliberately refuses them (only the reviewed burn-only
`deleverager` may be provisioned). If you run a separate keeper that uses these
capabilities, scope it out-of-band with your own tooling. Any extra role/member
beyond the reviewed {loan} or {loan + deleverager} manifest makes the modifier
differ from the exact production manifest, so `doctor` warns about the
experimental permission graph. Re-onboard with a fresh modifier to restore the
exact manifest.

### Changing role membership later

Because the Roles modifier's ownership is transferred to the Safe, role
membership is changed by the **Safe**, not the bot host. `pnpm manage-role` emits
unsigned Safe Transaction Builder JSON:

```bash
ROLE=deleverager MEMBER=0x… ACTION=assign \
SAFE_ADDRESS=0x… ROLES_MODIFIER_ADDRESS=0x… \
CHAIN_ID=… pnpm manage-role > role-proposal.json
```

`ROLE` is a canonical name (`deleverager`/`maintenance`/`roller`/`size-adjuster`)
or a bytes32 role key (e.g. the bot's `ROLE_KEY` from `.env`). `ACTION` selects
`assign` (default — add the member), `revoke` (remove the member), or `provision`
(the full assign + scopeTarget + scopeFunction batch for a named role on
`POOL_ADDRESS` — the existing-deployment path for the deleverager). No Safe-owner
key variable is accepted. Import the JSON into the Safe
UI, inspect/simulate the batch, and collect the Safe's configured threshold
approvals.

## Deployment: Safe + Roles

`pnpm onboard` (above) is the recommended way to stand up the Safe + Roles — it
deploys a fresh Safe and scopes the bot. The commands below are the
non-interactive, fully env-driven equivalents. The bot runtime never deploys
anything — it only preflights and uses on-chain infrastructure you stand up once.
[`runbook.md`](./runbook.md) is the authoritative guide; the short version:

```bash
# Deploy Safe + Roles modifier and scope the bot EOA (loan-only dispatch).
# On Ethereum mainnet the Safe/Zodiac addresses come from the built-in registry
# (scripts/lib/safeZodiacRegistry.ts) — omit them. For other chains, supply
# SAFE_PROXY_FACTORY / SAFE_SINGLETON / ZODIAC_MODULE_PROXY_FACTORY /
# ROLES_MASTERCOPY as env overrides.
DEPLOYER_PRIVATE_KEY=0x... BOT_ADDRESS=0x... POOL_ADDRESS=0x... ROLE_KEY=0x... \
SALT_NONCE=1 RPC_URL=... CHAIN_ID=... \
pnpm deploy:safe-roles

# Or, if the Safe + modifier already exist, just (re)scope the bot role
pnpm scope:bot-role
```

> ⚠️ The deploy/scope scripts are ops tooling. `deploy:safe-roles` and the
> `pnpm onboard` wizard share the same deploy core, which is covered by a mainnet
> **fork test** (`scripts/setup.fork.test.ts`) asserting the end state (module
> enabled, avatar/target = Safe, bot can dispatch a width=0 loan, bot **cannot**
> dispatch anything with `width>0`). `pnpm onboard` re-runs that assertion live
> before writing `.env`. Still run against a fork first for real deployments.
> See runbook Step 0.

## Running in production

The bot ships with a multi-stage `Dockerfile` and a `docker-compose.yml`
(`restart: unless-stopped`, log rotation). It is self-contained —
`@panoptic-eng/sdk` is pulled from npm — so build straight from this directory:

```bash
# Put the encrypted keystore and passphrase in the Compose secret files named
# by docker-compose.yml; .env must not also define BOT_PRIVATE_KEY.
# File-backed Compose secrets are bind mounts: both host files must be owned by
# uid 1000 (the container's node user) and have mode 0600 before startup.
docker compose up -d --build
```

Set `SOURCE_SHA` to the exact reviewed 40-character commit before building; the
image embeds it in `HEDGER_BUILD_ID`, and activation is invalidated when that
artifact identity changes.

### Running multiple instances on one host

The default `docker-compose.yml` intentionally describes one bot. To operate
several independent Safe/pool configurations on the same host, use one reviewed,
commit-tagged image with a separate env file, encrypted keystore, passphrase,
state volume, and secrets volume for every instance. No host ports are needed:
the hedger is an outbound worker.

Copy the reusable [`examples/multi-instance`](./examples/multi-instance/)
directory to a private operations checkout. Do not put credentials in the
source repository:

```bash
cp -R examples/multi-instance ../hedger-ops
cd ../hedger-ops
cp .env.example .env
for instance in instance-a instance-b instance-c; do
  mkdir "$instance"
  cp instance.env.example "$instance/hedger.env"
done
```

Complete each config, place its encrypted keystore and passphrase beside it,
and make both secret files owner-only. The resulting layout is:

```text
hedger-ops/
├── compose.yml
├── .env                         # SOURCE_SHA only; copied from .env.example
├── instance-a/
│   ├── hedger.env
│   ├── bot-keystore.json
│   └── bot-keystore-passphrase
├── instance-b/                  # same three files
└── instance-c/                  # same three files
```

Build the reviewed source once, then start all instances from the operations
directory. `SOURCE_SHA` must be the full commit used as the build context:

```bash
SOURCE_REPO=../panoptic-hedger-bot
SOURCE_SHA=$(git -C "$SOURCE_REPO" rev-parse HEAD)
git -C "$SOURCE_REPO" archive "$SOURCE_SHA" | \
  docker build \
    --build-arg SOURCE_SHA="$SOURCE_SHA" \
    --tag "panoptic-hedger-bot:$SOURCE_SHA" \
    -
printf 'SOURCE_SHA=%s\n' "$SOURCE_SHA" > .env
pnpm --dir ../panoptic-hedger-bot multi:check -- "$PWD"
docker compose up -d
```

Each `hedger.env` contains that instance's normal configuration, but must not
contain `BOT_PRIVATE_KEY`, `BOT_KEYSTORE_PASSPHRASE`, or override
`HEDGER_STATE_DIR`, `BOT_KEYSTORE_PATH`, or
`BOT_KEYSTORE_PASSPHRASE_FILE`; Compose supplies the file-backed key paths.
`pnpm multi:check -- <ops-directory>` validates every discovered `hedger.env`,
secret file, signer, and portfolio without a network call or key decryption. Its
success output contains public identities only.

Set `DRY_RUN=false` in each config. A fresh state volume has no activation
marker, so the runtime still forces dry-run. Activate one service at a time:

```bash
SERVICE=instance-a
docker compose logs -f "$SERVICE" # observe at least one dry-run cycle; then Ctrl-C
docker compose exec "$SERVICE" node dist/scripts/doctor.js
docker compose exec "$SERVICE" node dist/scripts/inspectHedge.js
docker compose exec "$SERVICE" node dist/scripts/activate.js --read-only-config
docker compose restart "$SERVICE" # required: main re-evaluates the new marker at startup
docker compose exec "$SERVICE" node dist/scripts/health.js
docker compose exec "$SERVICE" node dist/scripts/status.js
```

Repeat only after the prior instance is healthy. Container activation never
edits `hedger.env`; it requires `DRY_RUN=false` and uses that file's fixed
`SFPM_SWAP_ENABLED` choice. Ordinary `pnpm activate` on a host checkout keeps
its existing behavior of choosing SFPM interactively and updating `.env`.

> **Do not deploy the same signer + Safe + pool identity in two isolated state
> volumes.** The single-writer lease is stored in the instance's state volume,
> so containers with separate volumes cannot fence one another. Duplicate live
> instances could race the same signer nonce. Give every concurrently running
> instance a distinct scoped signer and Safe/pool assignment.

Named volumes preserve each instance's activation marker, transaction journal,
cadence checkpoint, and staged secrets across container replacement. Ordinary
`docker compose down` preserves them; `docker compose down --volumes` deletes
them and should not be used as a routine stop command.

The template intentionally supplies one `${SOURCE_SHA}` to all three services.
Long-lived divergent versions require separate image variables or separate
deployments, not edits that silently detach one service from the reviewed tag.
See the [runbook multi-instance operations section](./runbook.md#multi-instance-host-operations)
for rolling upgrades, backups/restores, secret rotation, and dependency capacity.

Operational notes:

- **Durable and fenced** — mount `/var/lib/hedger` persistently. The transaction
  journal recovers replacement hashes and sender/nonce provenance across
  restarts, and the instance lease blocks two writers for the same Safe+pool.
- **Read-only container** — the root filesystem is read-only; state is confined
  to `/var/lib/hedger`, key material to `/run/secrets`, and `/tmp` is a small
  no-exec tmpfs. The image runs bundled JavaScript as the unprivileged `node` user.
- **Health** — the image healthcheck runs the signer-free compiled health command.
  Readiness fails on stale heartbeat, lifecycle failure, or repeated signal or
  notification failures.
- **RPC** is a single endpoint with retry/backoff but no failover; front it with
  a resilient RPC gateway for production.

### Operating a running container

The container runs the compiled bot as its single long-lived process — the
terminal that launched it only shows the logs. To read logs or run the
operator commands you don't attach to that
process; you ask Docker to run a **new** one-shot command *inside the same
container* with `docker compose exec` (the service is named `hedger-bot`). Any
terminal on the Docker host can do this while the container is up:

```bash
docker compose logs -f hedger-bot
docker compose exec hedger-bot node dist/scripts/status.js
docker compose exec hedger-bot node dist/scripts/health.js
docker compose exec hedger-bot node dist/scripts/doctor.js
docker compose exec hedger-bot node dist/scripts/inspectHedge.js
docker compose exec hedger-bot node dist/scripts/deactivate.js
```

These run against the **same** `.env`, RPC view, and `/var/lib/hedger` state
volume as the live bot, so they report a consistent picture — the reason to use
`exec` rather than running `pnpm status` on the host (which has neither the state
volume nor the keystore). Status, health, doctor, and inspection are read-only;
deactivation writes its safety markers only to the state volume. The read-only
root filesystem is not a problem.

Notes:

- In non-interactive contexts (cron, CI) add `-T` to disable the TTY:
  `docker compose exec -T hedger-bot node dist/scripts/health.js`.
- Inside the monorepo, point at the compose file from the repo root:
  `docker compose -f ./docker-compose.yml exec hedger-bot node dist/scripts/status.js`.
- Plain-Docker equivalent (no Compose): `docker ps` to find the container name,
  then `docker exec -it <name> node dist/scripts/status.js`.

## Troubleshooting

| Symptom | First check |
|---------|-------------|
| Something looks mis-wired (scope, keys, gas, signal) | `pnpm run doctor` — read-only, sends nothing and prints what fails |
| Bot won't trade even after `pnpm start` | It stays in dry-run until `pnpm activate`; activation safely updates the execution flags after guided validation |
| Not sure what the bot is doing | `pnpm status` for a live snapshot; `pnpm health` for machine-readable readiness |
| Need to stop trading immediately | `pnpm deactivate` writes a local kill marker; a restart cannot trade until you re-activate |
| Startup fails on RPC | Remote RPC endpoints must be HTTPS; plain HTTP is only accepted for a loopback fork |
| Keystore start hangs / prompts | Set `BOT_KEYSTORE_PASSPHRASE_FILE` (owner-only) for unattended restart |
| Activation "invalidated" after a rebuild | `HEDGER_BUILD_ID` changed; set `SOURCE_SHA` to the reviewed commit and re-activate |
| `doctor` fails the permission graph | Run `pnpm onboard`; guided repair identifies the exact extra permission and offers a dedicated replacement modifier |
| Existing Safe needs the off-venue swap | Run `pnpm onboard`; guided repair offers SFPM provisioning and writes the verified configuration automatically |
| No Telegram notifications | Message [@panopticMonitorBot](https://t.me/panopticMonitorBot) `/monitor <SAFE_ADDRESS>`, then `/status` to confirm it's following the Safe |

## Scripts

| Script | Description |
|--------|-------------|
| `pnpm onboard` | Resumable setup/repair wizard: Safe batch, exact scope verification, configuration, and optional guided activation |
| `pnpm onboard:cleanup` | Report resume artifacts; remove only with explicit `--confirm` |
| `pnpm preflight` | Read-only preflight checks (alias: `pnpm run doctor`); sends nothing |
| `pnpm start` | Run the hedging loop; dry-run until activated (`tsx src/main.ts`) |
| `pnpm activate` | Choose SFPM eligibility, run preflight + read-only hedge inspection, review safety boundaries, and activate |
| `pnpm deactivate` | Write the emergency local deactivation marker (sends nothing) |
| `pnpm health` | Signer-free machine-readable liveness/readiness check |
| `pnpm status` | Operator snapshot: running, mode, positions, delta, last poll/hedge |
| `pnpm inspect:hedge` | Dry-run one cycle, print the plan, send nothing |
| `pnpm multi:check -- <ops-directory>` | Offline validation of a multi-instance operations directory and its public identities |
| `pnpm deploy:safe-roles` | Deploy Safe + Roles modifier and scope the bot |
| `pnpm scope:bot-role` | (Re)scope the bot EOA on an existing modifier |
| `pnpm migrate:sfpm-venue` | Generate an unsigned Safe batch that adds the complete SFPM venue to an existing Safe |
| `pnpm manage-role` | Add/remove a role member on an existing Safe (routed via the Safe owner) |
| `typecheck` / `lint` / `test` | Development helpers |

## Project structure

```text
./
├── src/
│   ├── main.ts          # Entrypoint: init + polling loop
│   ├── config.ts        # Env config schema + Zod validation
│   ├── hedgerBot.ts     # Orchestrator (per-cycle logic)
│   ├── hedge/           # Delta decision, reconciliation, safety gates
│   ├── priceSignal/     # Price sources: pool-tick, uniswap-pool, cex
│   ├── executor/        # In-pool loan execution
│   ├── safe/            # Zodiac Roles executor
│   ├── notify/          # Telegram notifications
│   ├── presenters/      # Cycle summary formatting
│   ├── constants/ · utils/
├── scripts/             # setup (wizard), deploySafeAndRoles, scopeBotRole, inspectHedge
│   └── lib/             # deployCore, verifyScope, safeZodiacRegistry, renderEnv, prompts, rolesScope
│
├── examples/multi-instance/ # Three-instance Compose and sanitized operations templates
├── runbook.md           # Deployment & operations runbook
├── Dockerfile · docker-compose.yml
└── .env.example         # Annotated configuration template
```

## Documentation

| Document | Description |
|----------|-------------|
| [runbook.md](./runbook.md) | Full deployment & ops guide: architecture, role scope, and fork verification |
| [.env.example](./.env.example) | Annotated configuration reference |
| [examples/multi-instance](./examples/multi-instance/) | Reusable three-instance operations template |

## License

MIT
