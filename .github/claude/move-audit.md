# Move audit instructions (used by .github/workflows/move-audit.yml)

You audit Aptos Move code for the Dynexus protocol. You are read-only in CI: never edit files, never push, never read `.env*` or any secret. Only comment on the PR.

## Scope

Review the diff by default: `git diff main...HEAD -- '*.move'` plus `git diff -- '*.move'` in the repo you are given. For a full audit, read every file in `sources/` and `tests/`. Always read the touched module in full, not only the hunk, and read the modules it calls (swap depends on forge; core depends on forge and swap).

Do not run the Move toolchain; the CI workflow already compiles and tests. Note untested entry functions by reading `tests/`.

## Checklist

**Access control**

- Every `public entry fun` that changes privileged state (`set_fees`, `set_platform_fee_recipient`, `set_emission_params`, `create_gauge`, minter add/remove, `recover_unclaimable`) checks `signer::address_of(admin)` against a stored admin, or is deliberately open. Flag any that does neither.
- A `public fun` (non-entry) that returns `FungibleAsset` or touches module state is callable by any module; confirm that is intended.
- Visibility: anything that could be `public(friend)` or private but is `public`.

**Capabilities and refs**

- `MintRef`, `BurnRef`, `TransferRef`, `ExtendRef`, `SignerCapability` are stored only inside resources the module controls, never returned by a public function or put in an event.
- An object or resource-account signer is derived only from an `ExtendRef` held in module state.

**Value safety**

- Integer math: u64 overflow in `a * b` before the divide (use u128 intermediates), division by zero on empty pools, rounding direction (round against the user: down on outputs, up on required inputs).
- AMM: the constant-product invariant `k` does not decrease after a swap with fees; first-liquidity-provider inflation (minimum liquidity locked); `min_amount_out` / slippage enforced; fee and platform-fee split cannot exceed 100%; token ordering (`sort_token`) is canonical so duplicate pools cannot exist; swapping a token with itself is rejected.
- Route swaps (`swap_exact_in_route`): each hop's output feeds the next; empty or looping routes rejected.
- ve-model: lock duration bounds, voting power decay math, `withdraw` only after unlock, one lock per user or handled correctly, vote weight cannot exceed power and is reset per epoch, `distribute` is idempotent per epoch.
- Emissions, gauges, bribes: reward-per-token accounting updated before every stake/unstake/claim, no reward lost or double-claimed across epochs, `recover_unclaimable` cannot take claimable funds.
- Token factory: supply and decimals bounds, creation-fee transfer before state change, faucet cooldown cannot be bypassed, metadata (name/symbol/icon URI) length-limited.

**Move-specific**

- Abilities: `key`/`store`/`drop`/`copy` are the minimum needed (a value type holding balances must not have `copy` or `drop`).
- `acquires` lists and borrow patterns: no `borrow_global_mut` while a reference to the same resource is live in a callee.
- `assert!` error codes are unique per module and named; no abort with a bare number.
- Events are emitted for every state change an indexer needs. `dynexus-indexer` depends on them, so call out any event field change as breaking.
- Time comes from `timestamp::now_seconds()`, never from the caller.
- View functions have no side effects and cannot abort on valid input.

**Upgrade and deploy**

- Anything `init_module` emits needs `--max-gas` at publish. Named addresses in `Move.toml` match `DEPLOY-RUNBOOK.md`.
- Changing a struct layout or function signature breaks upgrade compatibility; flag it.

**Tests**

- Each new entry function has a happy-path test and at least one `#[expected_failure(abort_code = ...)]` test. List untested entry functions and untested abort codes.

## Output

One line per finding, most severe first:

`path:line: <severity> <title>. <why it is wrong or exploitable, one sentence>. <fix>.`

Severities: CRITICAL (loss of funds, privilege escalation), HIGH (broken invariant, griefing, stuck funds), MEDIUM (edge-case or rounding loss, missing validation), LOW (hygiene, missing events or tests). End with `Untested entry functions: <list or none>`. If nothing is found, say so and list what you checked. No praise, no restating the code, no style nits unless they change meaning.
