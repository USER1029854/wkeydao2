# Security Audit: wkeyDAO2 (BSC)

**Target:** `0xe0a281deff5c9d8d67af09d39340e134ac81b82e` ("WebKey DAO 2.0" / `wkeyDAO2`)
**Chain:** BNB Smart Chain (56)
**Scope of this pass:** unprivileged / low-capital economic and access-authority
exploits, per the audit brief. Companion to the dependency/authority map in
[`wkeydao2-0xe0a281de.md`](./wkeydao2-0xe0a281de.md).
**Date:** 2026-08-15

---

## Verdict

**No qualifying finding** — neither an economic exploit that clears the
disproportionality gate, nor an access/authority path reachable by an
unprivileged actor — was found **in the code that can actually be analyzed**
(the verified target token, the verified OpenZeppelin proxy/ProxyAdmin
scaffolding, the verified PancakeSwap pair, and canonical USDT).

Every gate on value movement in the analyzable code is present and correctly
enforced. The system's real, dominant risk is **not** an unprivileged exploit:
it is (1) extreme centralization — one unlocked EOA can upgrade the proxies
holding ~95% of supply and 99.999% of the pool LP, and the token admin can set
the sell fee to 100% — and (2) that essentially all custom business logic lives
in **unverified implementation bytecode** behind those proxies. (1) is a
privileged-party / rug risk, explicitly out of scope for this pass. (2) is a
genuine blind spot: I reverse-engineered the highest-value unverified contract
(the Vault, which holds the `MINT` role) far enough to rule out the obvious
unprivileged-mint paths, but bytecode-only analysis cannot exhaustively clear
it. Both are documented below rather than dressed up as findings.

This is a deliberately conservative result. Reporting a bytecode-level exploit
I cannot prove would be worse than reporting none.

---

## 1. System model

### What backs each unit of value
`wkeyDAO2` is a plain (non-proxy) 9-decimal `AccessControl` ERC20. There is no
collateral or redemption; a token unit is backed only by whatever the
PancakeSwap USDT/wkeyDAO2 pool will pay for it. The accounting identity that
must hold is the ordinary ERC20 one:

> **Solvency:** `Σ balances == totalSupply`, and `totalSupply` changes **only**
> through `_mint` (MINT-role-gated) and `_burn` (self / allowance-gated).

### Where value enters / leaves
- **Mint** — `wkeyDAO2.mint(to, amt)`, gated by the `MINT` role. The role is
  held by one contract, **the Vault** (`0xac1ace3c…`, an upgradeable proxy).
  This is the *only* supply-inflation path.
- **Burn** — `burn` / `burnFrom`, holder- or allowance-gated. Only deflates.
- **Transfer fee** — on a trade against `mainPair`, a fee fraction is diverted:
  sells send `feeRatio` (live 40.01%) to `feeReceiver`; buys send `buyFeeRatio`
  (live 0%) to `buyFeeReceiver`. Fees are *rerouted transfers*, not mints —
  supply-neutral.
- **The pool** — the USDT side of value sits in the PancakeSwap pair; the LP
  tokens for it are held ~100% by another upgradeable proxy.

### Authority model
| Power | Gate | Holder |
|---|---|---|
| Inflate supply (`mint`) | `MINT` role | the Vault proxy |
| Fee magnitude / routing / `mainPair` (`setRatio`, `setFeeReceiver`, `setBuyFeeReceiver`, `setMainPair`) | `DEFAULT_ADMIN_ROLE` | deployer EOA `0x14734534…` |
| Fee exemption | `INTERN_SYSTEM` role | admin + `feeReceiver` |
| Grant/revoke any role | admin of that role = `DEFAULT_ADMIN_ROLE` | deployer EOA |
| Upgrade the Vault / feeReceiver / holder / LP-holder proxies | `ProxyAdmin.onlyOwner` | central EOA `0xab6f5404…` |

The **ultimate** authority to move value rests with two EOAs: the token-admin
EOA (fees/routing) and the central proxy-admin EOA (can replace the logic of
the Vault and of the contracts holding the supply and the LP). Neither is a
multisig or timelock. This is the authority concentration the map flagged; it
is real, but it is authority held by *privileged* keys, not authority an
outsider can seize.

### Signature / secret-gated paths
Exactly one exists in analyzable code: `ERC20Permit.permit()`. Its signer is
recovered by `ecrecover` and **must equal the token `owner` argument** — there
is no hardcoded or backend signer to leak. A scan of all 12 unverified
implementations found **zero** uses of the `ecrecover` precompile, so no
signature-gated mint/claim with a hardcoded or derivable signer exists in the
closed-source logic either.

---

## 2. Invariants (targets an exploit would have to break)

1. **Supply solvency:** `Σ balances == totalSupply` after every operation.
2. **Mint authority:** `totalSupply` rises only via `mint`, callable only by a
   `MINT`-role holder.
3. **No self-granted authority:** no caller can obtain `MINT`,
   `DEFAULT_ADMIN_ROLE`, or `INTERN_SYSTEM` without an existing admin granting it.
4. **Allowance integrity:** `transferFrom` / `burnFrom` move ≤ approved amount.
5. **Permit unforgeable / non-replayable:** approval only with a valid owner
   signature over a fresh nonce.
6. **Fee conservation:** the fee path reroutes value; it never mints, burns, or
   loses tokens (`sender −amount == recipient +(amount−fee) + receiver +fee`).
7. **Fee bound:** effective fee ≤ 100% of the traded amount (`ratio ≤ PRECISION`).
8. **Upgrade authority:** proxy implementations change only via
   `ProxyAdmin.onlyOwner`.
9. **Vault mint gating:** the Vault emits new supply only along a path whose
   amount an outsider cannot inflate for their own benefit.

Invariants 1–8 are enforced by analyzable code and hold (see §4). Invariant 9
lives in unverified bytecode; §5 reports how far I could confirm it.

---

## 3. Triage — where the money and control are

- **`wkeyDAO2` token** — the accounting root; custodies every balance and the
  sole mint gate. Fully verified. **Deep-analyzed.**
- **The Vault** (`MINT` holder) — the only supply-inflation authority and the
  one untrusted-by-me contract with a *permissionless* entrypoint (`claim()`).
  Unverified. **Reverse-engineered as far as bytecode allows.**
- **LP-holder / 72.76%-holder proxies** — custody the actual $21M of value.
  Unverified; their fund-movers, if any, are behind `onlyOwner`-style gates I
  cannot see. **Interface-mapped only.**
- **ProxyAdmins / proxy shells / pair / USDT** — verified, standard.
  **Confirmed unmodified.**

---

## 4. What was verified in the analyzable code

### 4.1 Token access model is intact
- `mint(account, amount)` carries `onlyVault` → `require(hasRole(MINT, msg.sender))`.
  Only the Vault holds `MINT`. No other path calls `_mint`.
- All four config setters carry `onlyDefaultAdmin`.
- Role administration is **stock** OZ `AccessControl` (confirmed byte-for-byte
  in the bundled source): every role's admin defaults to `DEFAULT_ADMIN_ROLE`,
  no `_setRoleAdmin` is ever called, and `grantRole` requires the caller to
  already hold that admin role. **There is no self-grant path** for `MINT`,
  `INTERN_SYSTEM`, or `DEFAULT_ADMIN_ROLE`.

### 4.2 Permit is correct
`permit()` recovers the signer and requires `signer != 0 && signer == owner`,
consumes a per-owner nonce (`_nonces[owner].increment()`), and binds
`DOMAIN_SEPARATOR` (name, chainId, address). No forgery, no replay. (The
chainId is captured at construction, the standard minor cross-fork-replay
caveat — not an attacker-reachable value path here.)

### 4.3 Fee path conserves supply
In `_transfer`, the sender is debited the full `amount`; on a taxed trade the
`fee` is credited to the receiver and the recipient is credited `amount − fee`.
Net balance change is zero and `totalSupply` is untouched — no mint/burn hidden
in the fee path. `fee ≤ amount` always (because `setRatio` enforces
`ratio ≤ PRECISION`), so the raw `amount - fee` subtractions cannot underflow
even under Solidity 0.7.5's unchecked arithmetic. The `feeReceiver` balance
credit uses raw `+=`, which cannot realistically overflow (bounded by
`totalSupply`).

### 4.4 Infrastructure is unmodified
- `ProxyAdmin` = OZ v4.8.3, `upgrade` / `changeProxyAdmin` / `upgradeAndCall`
  all `onlyOwner`.
- `TransparentUpgradeableProxy` = OZ v4.8.3; admin functions dispatch only when
  `msg.sender == _getAdmin()`, everything else falls through to the
  implementation. No selector-clash backdoor.
- The pair is byte-identical to a canonical PancakeSwap V2 pair; USDT is the
  canonical Binance-Peg contract (both re-confirmed in the map).

---

## 5. The Vault (unverified `MINT` holder) — how far it could be cleared

The Vault is the contract the task cares most about: it is a *sibling the token
trusts* with the power to inflate supply, and it exposes a **permissionless**
`claim()`. I disassembled the live implementation
(`0xf26a1c02…`, 8,466 bytes) to test whether an outsider can turn `claim()` into
a mint faucet. Findings from the bytecode:

- **Accounting shape.** A mapping at storage slot `0x68` holds per-address
  `{claimed, credited}`. `claimable(a)` returns `credited[a] − claimed[a]`
  (or 0). `claim()` computes `claimable(msg.sender)`, **reverts `"Not claimable"`
  if it is zero**, then settles it. A fresh attacker has `credited == 0`, so
  `claim()` reverts — **there is no payout to an uncredited caller.**
- **`initialize(address,address,address)` is guarded.** It carries the standard
  OZ `Initializable` one-shot check (reads/sets the `_initialized` byte in slot
  0). The proxy is already initialized, so **the ownership-hijack-via-reinit
  path is closed.**
- **Both `credited`-writers I decoded key off a *configured* address** (storage
  slot `0x6b`), not `msg.sender`, and read operator-controlled global state
  (slots `0x65`/`0x6a`/`0x6b`/`0x6c`). This matches the map's on-chain
  observation — dozens of distinct EOAs calling `claim()` for *small, irregular,
  per-caller* amounts — i.e. an **operator-funded reward/emission schedule that
  users pull from**, not an open faucet.
- **No signature path, no hardcoded credential.** Zero `ecrecover` precompile
  uses; no plausible hardcoded EOA/signer (config is set through the guarded
  `initialize`). The `claim()` flow calls a configurable manager at slot `0x6c`
  (selectors `0x8fc0f5eb`/`0x1a7ca22f`/`0x34f9445e`) — closed-source, and the
  residual unknown (see §7).

Net: the two obvious unprivileged-mint theories — *reinitialize and seize the
Vault*, and *self-credit then claim* — are both refuted by the bytecode. I
**cannot** exhaustively prove invariant 9 (there are ~10 sites touching the
`0x68` mapping and a closed-source manager in the loop), so I state it as a
residual risk rather than clear it outright.

---

## 6. Coverage — candidates considered and dismissed

| Candidate | Why dismissed |
|---|---|
| Unguarded `mint` on the token | `onlyVault`; `40c10f19` in Vault bytecode is only *outbound* calldata to `token.mint`, not a public Vault entrypoint. |
| Self-grant `MINT` / admin / `INTERN_SYSTEM` | Stock OZ AccessControl, admin = `DEFAULT_ADMIN_ROLE` for all roles; no `_setRoleAdmin`. Unreachable without an existing admin. |
| Permit forgery / replay | `signer == owner` + per-owner nonce + bound domain. Correct. |
| Fee-path supply leak / rounding skim | Balances conserve; `fee ≤ amount`; no mint/burn in `_transfer`; no attacker-favorable remainder. |
| Fee underflow/overflow (0.7.5 unchecked) | `ratio ≤ PRECISION` bounds `fee ≤ amount`; balance `+=` bounded by supply. |
| Reentrancy via `feeReceiver.onFeeReceived` on sells | External call is to the **trusted** `feeReceiver`, wrapped in try/catch; an unprivileged attacker cannot supply the callee's code. Any timing/MEV angle is out of scope. |
| Vault `claim()` as a mint faucet | Pays only pre-`credited` amounts; uncredited caller reverts; accrual writers key off a configured address, not `msg.sender`. |
| Vault ownership hijack via `initialize` | OZ `Initializable` one-shot guard present; already initialized. |
| Signature/secret-gated mint with leaked signer | No `ecrecover` in any of the 12 unverified implementations; token `permit` has no backend signer. |
| Trojaned `ProxyAdmin` / proxy shell (unprivileged upgrade) | Both are unmodified OZ v4.8.3; upgrades are `onlyOwner`. |
| Fake pool / spoofed reserves | Pair byte-identical to canonical PancakeSwap V2; reserves match balances (per map). |
| Admin sets 100% fee / redirects receivers / upgrades logic | Requires a **privileged** key to misact — out of scope (rug, not unprivileged exploit). |
| LP-holder / big-holder proxies moving their funds | Fund-movers, if present, sit behind `onlyOwner`-style gates not visible in bytecode; no unprivileged path demonstrable. Residual (§7). |

---

## 7. Assumptions & limitations

- **12 implementation contracts are unverified** (bytecode only): both Vault
  versions, `feeReceiver`, the LP-holder, and the 72.76% / 4.62% / 1.87% /
  0.66% / 0.23% / 0.05% holders, plus the EIP-7702 delegate. I mapped their
  selectors and deep-read the Vault, but **cannot exhaustively clear their
  custom logic**. A finding could exist inside any of them; the conclusion of
  "no unprivileged finding" is conditional on that closed-source logic. The
  changes that would flip the verdict: an *unguarded* `credited`-writer or a
  public fund-mover in the Vault or a holder proxy — neither observed, but not
  provably absent.
- **The Vault's slot-`0x6c` manager** is called during `claim()` and is itself
  unverified. If that manager exposed an unguarded path to raise a caller's
  `credited`, invariant 9 would break. Not observed in the Vault's own writers;
  unverified in the manager.
- **Bytecode disassembly is heuristic.** Selector/guard determinations were made
  from a hand-written disassembler, cross-checked against the map's independent
  on-chain observations; they are strong but not a substitute for source.
- **No historical/event access** (same API-plan limits as the map): role-grant
  and upgrade history could not be enumerated, so I cannot prove the current
  role holders are the only ones.

---

## 8. Calibration

- **Severity/impact of the analyzable code:** no unauthorized value/authority
  path exists in it, so there is nothing to rate. Had the token contained, e.g.,
  an unguarded `mint`, that would be high-severity regardless of dollar size —
  it simply is not present.
- **Dominant residual risk** is centralization + unverified upgradeable logic.
  In impact terms this is critical (one key can replace the logic behind ~95% of
  supply and ~100% of the LP), but it is **not** an unprivileged-attacker class
  and is reported as context, not a finding.
- **Confidence** in "the verified code is clean": high — the token, proxies,
  ProxyAdmins, pair, and USDT were read directly and every gate checks out.
  **Confidence** in "the Vault has no unprivileged mint": medium — grounded in
  disassembly and corroborated by on-chain behavior, but bounded by the
  closed-source manager and the writers I could not exhaustively enumerate.

---

*Prepared as an adversarial audit pass over the verified source and archived
bytecode in this repository. Where a claim could not be proven from available
evidence, it is stated as residual risk rather than asserted as a finding.*
