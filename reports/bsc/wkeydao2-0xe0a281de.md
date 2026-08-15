# Contract Graph: wkeyDAO2 (BSC)

**Target:** `0xe0a281deff5c9d8d67af09d39340e134ac81b82e` ("WebKey DAO 2.0" / `wkeyDAO2`)
**Chain:** BNB Smart Chain (BSC, chainid 56)
**Mapped:** 2026-08-15, live reads taken at BSC blocks ≈116,119,699–116,131,000
**Purpose:** Pre-audit dependency/authority map. No exploitability judgment is made here — this is a discovery pass so the audit doesn't start with blind spots.

> Skip to: [Executive summary](#executive-summary) · [Downstream graph](#downstream-graph-what-the-target-leans-on) · [Upstream graph](#upstream-graph-what-holds-power-over-the-target) · [Genuineness checks](#genuineness-checks) · [Full address inventory](#full-address-inventory) · [Unresolved / gaps](#unresolved--gaps)

---

## Executive summary

The token contract itself is small and unremarkable: a plain (non-proxy) `AccessControl`-gated ERC20 with a sell fee, a buy fee, and a `mint()` restricted to whoever holds a `MINT` role. Everything interesting is in what it's wired to and who holds power over it:

1. **Live fee state diverges sharply from what the source code implies.** The source's `feeRatio` default is commented `// 4% sell fee`, but the *current on-chain value* is **40.01%**. The buy fee was deployed at **100%** (buying was disabled at launch by design) and is currently **0%**. Both were changed post-deployment by whoever holds `DEFAULT_ADMIN_ROLE` — code intent and chain reality diverge exactly where the task expected them to.
2. **The `MINT` role is held by an upgradeable proxy ("the Vault"), and its implementation has been silently swapped at least once.** Etherscan's cached "Implementation" pointer and the value actually stored in the proxy's EIP‑1967 slot right now are two *different, both-unverified* addresses with different bytecode. Neither has published source.
3. **A single externally-owned account (EOA), not a multisig or timelock, sits above at least 8 upgradeable proxy contracts** that collectively hold ≈94.6% of total token supply and ≈99.999% of the PancakeSwap LP tokens for the main pair (i.e. practical unilateral control of the entire ~$21M pool), plus the Vault (mint trigger) and the fee-receiver (sell-fee custody). This EOA holds no role on the token itself — its power is entirely indirect, via proxy-admin ownership — which is exactly the kind of authority that reading only the token's own code would never surface.
4. **Every custom implementation contract in that constellation is unverified.** Only the generic scaffolding (proxy shells, `ProxyAdmin`s, the PancakeSwap pair, the USDT token) is open source. The actual business logic — what triggers minting, what the fee receiver does with proceeds, what governs the majority-supply and LP-holding contracts — is closed-source bytecode across the board.
5. **The pool itself checks out as genuine**: the pair is byte-for-byte identical to a canonical, long-established PancakeSwap V2 pair, its factory matches PancakeSwap's real factory, and its reserves match actual token balances to within 0.00001%. The centralization risk here is not a fake pool — it's real liquidity sitting almost entirely under one uncontrolled, unlocked, single-key-administered proxy.

---

## The target contract

`0xe0a281deff5c9d8d67af09d39340e134ac81b82e` — verified, **not a proxy**, Solidity `0.7.5` (compiler `v0.7.5+commit.eb77ed08`), MIT-adjacent AGPL-3.0-or-later license. Inherits a hand-rolled `ERC20Permit` + `VaultOwned` (thin `AccessControl` wrapper) + custom transfer-fee logic. Full source pulled via BscScan `getsourcecode` (5 files: the contract itself + 4 stock OpenZeppelin dependencies — `AccessControl`, `EnumerableSet`, `Address`, `Context` — unmodified).

Constructor args (from BscScan `ConstructorArguments`):
`_feeReceiver = 0xea52fe6730078b5a55c26971ec3351eba873aa91`, `_buyFeeReceiver = 0x14734534efc59d3dcdbecccfe79c74fda0e124a8`, `_buyFeeRatio = 100000` (= `PRECISION`, i.e. **100% — buying was disabled at deployment** and later re-enabled by the admin; a fairly standard anti-snipe launch gate, not inherently sinister, but it does confirm the admin has exercised `setRatio` at least once).

Roles defined: `DEFAULT_ADMIN_ROLE` (OZ built-in, `0x00`), `MINT` (`keccak256("MINT")`), `INTERN_SYSTEM` (`keccak256("INTERN_SYSTEM")`, used to exempt addresses from the buy/sell fee when trading against `mainPair`).

### Live state (read directly from chain, not from source)

| Variable | Source-code implication | **Live value (now)** |
|---|---|---|
| `feeRatio` (sell fee) | `4 * 1e3` = 4%, commented "4% sell fee" | **40,010 / 100,000 = 40.01%** |
| `buyFeeRatio` (buy fee) | constructor arg = 100,000 = 100% | **0 / 100,000 = 0%** |
| `mainPair` | set post-deploy via `setMainPair` | `0xb720ea2a201c03578cca05191e8b4ab859704cfe` |
| `feeReceiver` | constructor arg | `0xea52fe6730078b5a55c26971ec3351eba873aa91` (unchanged since deploy) |
| `buyFeeReceiver` | constructor arg | `0x14734534efc59d3dcdbecccfe79c74fda0e124a8` (unchanged since deploy) |
| `totalSupply` | — | 414,998,344.577339524 wkeyDAO2 (9 decimals) |
| `decimals` / `name` / `symbol` | — | 9 / "WebKey DAO 2.0" / "wkeyDAO2" (matches source) |

Role membership confirmed **live**, by direct `hasRole()` calls against specific candidates (see [gaps](#unresolved--gaps) for why this can't be an exhaustive enumeration):

| Role | Confirmed current holder | Also holds |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | `0x14734534efc59d3dcdbecccfe79c74fda0e124a8` (EOA) | Also the deployer (per GoPlus `creator_address`), the configured `buyFeeReceiver`, and `INTERN_SYSTEM` |
| `MINT` | `0xac1ace3c20d6772436c9fc79d07b802c03e313cc` ("the Vault", proxy — see below) | — |
| `INTERN_SYSTEM` | `0x14734534efc59d3dcdbecccfe79c74fda0e124a8` (deployer) and `0xea52fe6730078b5a55c26971ec3351eba873aa91` (feeReceiver proxy) | fee-exempt when trading against `mainPair` |

`DEFAULT_ADMIN_ROLE` governs `setMainPair`, `setFeeReceiver`, `setBuyFeeReceiver`, `setRatio` — i.e. fee routing, fee magnitude, and which pair triggers fee logic at all, entirely at this one EOA's discretion, with no timelock.

---

## Downstream graph (what the target leans on)

```
wkeyDAO2 (target)
 ├─ mainPair ───────────► PancakeSwap V2 pair (genuine, verified below)
 │                          ├─ token0: USDT (canonical Binance-Peg BSC-USD)
 │                          └─ token1: wkeyDAO2
 ├─ feeReceiver ─────────► TransparentUpgradeableProxy
 │                          ├─ implementation: UNVERIFIED bytecode
 │                          └─ admin: ProxyAdmin → owner: central EOA (see upstream)
 └─ buyFeeReceiver ──────► plain EOA (= deployer, = DEFAULT_ADMIN_ROLE holder)
```

### `mainPair` — `0xb720ea2a201c03578cca05191e8b4ab859704cfe`
PancakeSwap V2 pair, verified `ContractName: PancakePair`, compiler `v0.5.16`, **not a proxy**.
- `factory()` → `0xcA143Ce32Fe78f1f7019d7d551a6402fC5350c73` — the real, canonical PancakeSwap V2 Factory on BSC.
- `token0()` → `0x55d398326f99059fF775485246999027B3197955` (USDT), `token1()` → the target token. Matches DexScreener's listing exactly.
- **Bytecode is byte-for-byte identical** (SHA-256 of runtime code matches) to the long-established, canonical WBNB/BUSD PancakeSwap V2 pair (`0x58F876857a02D6762E0101bb5C46A8c1ED44Dc16`) — this is a genuine, unmodified PancakeSwap pair, not a disguised clone.
- `getReserves()` vs actual `balanceOf()` on both tokens agree to within ~0.00001% (small delta is just trades between the two calls) — reserves are not stale or spoofed.

### `USDT` (pair's other side) — `0x55d398326f99059fF775485246999027B3197955`
Canonical Binance-Peg BSC-USD. Verified, `ContractName: BEP20USDT`, not a proxy. This is the same address used across virtually all BSC DeFi; no indication of impersonation.

### `feeReceiver` — `0xea52fe6730078b5a55c26971ec3351eba873aa91`
Called on every sell via `IFeeReceiver(feeReceiver).onFeeReceived(fee)` (wrapped in try/catch, so a revert here doesn't block the transfer — but the receiver still gets custody of the fee tokens first). Resolved:
- **`TransparentUpgradeableProxy`** (verified shell, compiler `v0.8.9`).
- Implementation (EIP-1967 slot, read live): `0x117a36f86ea3a277588503347c8b578f2780bba8` — **UNVERIFIED**, 13,264 bytes of bytecode. Matches Etherscan's cached pointer (no discrepancy on this one).
- Admin: `0x929d5b145f0b90fa438ebf630429825281bfa181` — a verified, standard OpenZeppelin `ProxyAdmin`.
- That `ProxyAdmin`'s `owner()` → `0xab6f54048d890d1fdc04ff6545547fd371cf949c` — a plain **EOA** (no code). See [Upstream](#the-central-authority) — this is the same key that controls the Vault.

### `buyFeeReceiver` — `0x14734534efc59d3dcdbecccfe79c74fda0e124a8`
Confirmed **EOA** (`eth_getCode` → `0x`). Currently receives nothing (`buyFeeRatio` = 0%), but this is the *same* address that holds `DEFAULT_ADMIN_ROLE` — so the one account that can redirect buy-fee proceeds is the same account that can raise the buy fee off zero, at will, no delay.

---

## Upstream graph (what holds power over the target)

This is the direction the task flagged as commonly missed, and it's where the real surface area is. Two independent chains of authority converge on the token, plus a third one discovered only by looking at *who holds the token's own supply* — a relationship the token's own code never states.

### 1. The Vault (`MINT` role holder) — `0xac1ace3c20d6772436c9fc79d07b802c03e313cc`
Confirmed via live `hasRole(MINT, this)` = `true`.
- **`TransparentUpgradeableProxy`.**
- **Implementation discrepancy, confirmed real:** Etherscan's cached implementation is `0x7951881bf88c8f6ad205dfa5c322beffb10c6094`; the value actually stored in the live EIP-1967 implementation slot right now is `0xf26a1c02cae586306437515d396ccda6bcc42f3a`. Independently confirmed these are genuinely different contracts — their runtime bytecode SHA-256 hashes don't match. **Both are unverified.** This proves the Vault's logic has been upgraded at least once since Etherscan last indexed it, to another closed-source implementation.
- Admin: `0xe33aa245b3d74d4117caa00564ac55d5fa2b99cb` — verified `ProxyAdmin`. Owner → `0xab6f54048d890d1fdc04ff6545547fd371cf949c` (the same central EOA as above).
- **Observed behavior** (from live logs — see [gaps](#unresolved--gaps) for why this is a recent window, not full history): the Vault exposes a permissionless `claim()` (selector `0x4e71d92d`). In an ~8,000-block (~hours) sample, dozens of distinct EOAs called it, each call minting a small, irregular amount (observed range: ~0.06 to ~892 tokens per call) of wkeyDAO2 **to the Vault itself**, not to the caller. The Vault's own token balance at snapshot time was 0 — it doesn't accumulate what it mints, so something (unverified logic) moves or accounts for it elsewhere immediately.
- The Vault does **not** hold `INTERN_SYSTEM` (checked live) — its own mint-triggered transfers aren't fee-exempt by that mechanism (though the mint event itself isn't a `mainPair` trade, so ordinary transfer fees wouldn't apply to it anyway).

### 2. `DEFAULT_ADMIN_ROLE` — `0x14734534efc59d3dcdbecccfe79c74fda0e124a8`
Confirmed EOA, confirmed deployer (GoPlus `creator_address`), confirmed current role holder via live `hasRole`. Controls fee routing, fee magnitude, and `mainPair` directly on the token, with no delay or second signer.

### 3. The central authority
The most important structural fact in this whole map: **one EOA, `0xab6f54048d890d1fdc04ff6545547fd371cf949c`, owns three separate `ProxyAdmin` contracts that together administer at least 8 upgradeable proxies controlling the overwhelming majority of this token's supply and liquidity** — discovered not from the token's code, but by resolving *who holds the token's own balance*.

GoPlus's holder snapshot (cross-checked against live `balanceOf` spot-checks) shows the top non-burn holders are almost all contracts. Resolving each one:

| Holder | % of supply | Type | Implementation | Admin (`ProxyAdmin`) | Owner |
|---|---|---|---|---|---|
| `0x92c5ff8f197f668ba44ecbf4bd16a66853c2ea4e` | **72.76%** | `TransparentUpgradeableProxy` | `0xc4d966b76df79a359bb2e45ae7268d58826a6a4d` — **unverified** | `0x9c9f7c6526146a6fba69e5451b9e9f47783c3155` | central EOA |
| `0x14dbddb81e56bff3339438261f49d8a5d45f2ef4` | 4.62% | `TransparentUpgradeableProxy` | cached `0xa39ffb600a98892c386020c0969c72fee04a80e5` vs **live** `0x43b43317448dc96aa0cea7cca523a7b7aed21ba3` — **discrepancy, both unverified** | `0xe33aa245b3d74d4117caa00564ac55d5fa2b99cb` (same admin as the Vault) | central EOA |
| `0xa8acdd81f46633b69acb6ec5c16ee7e00cc8938d` | 1.87% | `TransparentUpgradeableProxy` | `0x8a47b0f08cd58e58a550fcbc205e179eb679afa9` — unverified | `0xe33aa245...` | central EOA |
| `0x30ea3d7a3b1cbc54b3e4ef028a751de6b7a5ed80` | 0.66% | `TransparentUpgradeableProxy` | `0xdbb5696806ac2e5427eebc1fd72b0b630a513253` — unverified | `0x929d5b14...` (same admin as feeReceiver) | central EOA |
| `0xa50eda2c4fc65c3197ede96ba59631cbc9ab8673` | 0.23% | `TransparentUpgradeableProxy` | `0xbc17aa354f573103df4494eee265563d30272d9e` — unverified | `0xe33aa245...` | central EOA |
| `0x124763985d17ce87d1791015f632dc04fd5bc30f` | 0.05% | `TransparentUpgradeableProxy` | `0x09b33161bd1461033cf1733546c383a05216c764` — unverified | `0x9c9f7c65...` | central EOA |
| `0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0` | 0.09% | **EIP-7702-delegated EOA** (not EIP-1967) | delegate `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` — unverified, 2,725 bytes | — | EOA itself (can retarget delegation) |
| `0x000...dead` (burn) | 14.07% | n/a | — | — | — (genuinely burned) |

Plus, separately, the **LP token** for `mainPair` itself:

| LP holder | % of LP supply | Type | Implementation | Admin | Owner |
|---|---|---|---|---|---|
| `0xaa20cbf7fe90f131033731c8b6d6b507d8a21dec` | **99.9993%** | `TransparentUpgradeableProxy` | `0x957049a029d53582e0cb3ab5a5c45adee3922a5c` — unverified | `0x9c9f7c6526146a6fba69e5451b9e9f47783c3155` (same admin as the 72.76% holder) | central EOA |

That LP position is **not locked, not burned, not in a recognized locker contract** — GoPlus's own lock heuristic flags it `is_locked: 0`. Practically all of the pool's ~$21M in reserves sits behind a proxy whose logic the central EOA can swap at any moment.

**Net picture:** `0xab6f54048d890d1fdc04ff6545547fd371cf949c` — a bare EOA, no multisig, no timelock, holding no role on the token itself — sits above the Vault (mint trigger), the fee receiver (sell-fee custody), the single largest token holder (72.76% of supply), the LP holder (99.999% of the pool), and 4 smaller holder proxies (another ~2.8% of supply combined). Its authority is entirely indirect (proxy-admin ownership), which is exactly why reading only the target contract's source would never surface it.

---

## Genuineness checks

- **Pair authenticity:** confirmed genuine — canonical factory, byte-identical bytecode to a long-established reference PancakeSwap V2 pair, reserves match live balances.
- **USDT authenticity:** canonical Binance-Peg BSC-USD address, standard verified contract.
- **Proxy shells:** every `TransparentUpgradeableProxy` and `ProxyAdmin` encountered is the standard, verified OpenZeppelin implementation (compiler `v0.8.9+commit.e5eed63a` throughout, consistent with all being deployed by the same toolchain/team) — the shells themselves are not modified. It is exclusively the *implementations behind them* that are unverified.
- **LP lock status:** checked directly — not locked. GoPlus concurs.
- **Cross-validation:** liquidity ($21.16M live vs $21.29M in the discovery brief), pool age (217 days exactly, both from live `getReserves` timestamp math and DexScreener `pairCreatedAt`), and sell tax (40.01% live read vs GoPlus's independently-computed `sell_tax: 0.4001`) all agree across independent sources.

---

## Full address inventory

| Address | Role in graph | Verified source? | Notes |
|---|---|---|---|
| `0xe0a281deff5c9d8d67af09d39340e134ac81b82e` | **Target** — wkeyDAO2 token | Yes | Not a proxy |
| `0xb720ea2a201c03578cca05191e8b4ab859704cfe` | `mainPair` (downstream) | Yes | Genuine PancakeSwap V2 pair |
| `0xca143ce32fe78f1f7019d7d551a6402fc5350c73` | PancakeSwap V2 Factory (downstream, via pair) | Canonical/well-known | Not independently re-verified beyond address match |
| `0x55d398326f99059fF775485246999027B3197955` | USDT / pair token0 (downstream) | Yes | Canonical Binance-Peg BSC-USD |
| `0xea52fe6730078b5a55c26971ec3351eba873aa91` | `feeReceiver` (downstream) | Proxy shell yes / impl **no** | See implementation below |
| `0x117a36f86ea3a277588503347c8b578f2780bba8` | feeReceiver implementation | **No — unverified** | 13,264 bytes bytecode |
| `0x929d5b145f0b90fa438ebf630429825281bfa181` | feeReceiver's `ProxyAdmin` | Yes | owner → central EOA |
| `0x14734534efc59d3dcdbecccfe79c74fda0e124a8` | `buyFeeReceiver`; deployer; `DEFAULT_ADMIN_ROLE` + `INTERN_SYSTEM` holder | EOA (no code) | Second controlling key |
| `0xac1ace3c20d6772436c9fc79d07b802c03e313cc` | **Vault** — `MINT` role holder (upstream) | Proxy shell yes / impl **no** | See both implementations below |
| `0x7951881bf88c8f6ad205dfa5c322beffb10c6094` | Vault impl (Etherscan-cached, stale) | **No — unverified** | Different bytecode from live impl |
| `0xf26a1c02cae586306437515d396ccda6bcc42f3a` | Vault impl (live, current) | **No — unverified** | Confirmed different bytecode from cached |
| `0xe33aa245b3d74d4117caa00564ac55d5fa2b99cb` | Vault's `ProxyAdmin` (also admins two holder proxies) | Yes | owner → central EOA |
| `0xab6f54048d890d1fdc04ff6545547fd371cf949c` | **Central authority** — owns all 3 `ProxyAdmin`s | EOA (no code) | No role on token itself; power is entirely indirect |
| `0x92c5ff8f197f668ba44ecbf4bd16a66853c2ea4e` | 72.76% supply holder (upstream, via holder analysis) | Proxy shell yes / impl **no** | |
| `0xc4d966b76df79a359bb2e45ae7268d58826a6a4d` | 72.76%-holder implementation | **No — unverified** | |
| `0x9c9f7c6526146a6fba69e5451b9e9f47783c3155` | `ProxyAdmin` for 72.76%-holder and LP-holder | Yes | owner → central EOA |
| `0xaa20cbf7fe90f131033731c8b6d6b507d8a21dec` | 99.999% LP-token holder (upstream) | Proxy shell yes / impl **no** | Not locked |
| `0x957049a029d53582e0cb3ab5a5c45adee3922a5c` | LP-holder implementation | **No — unverified** | |
| `0x14dbddb81e56bff3339438261f49d8a5d45f2ef4` | 4.62% supply holder | Proxy shell yes / impl **no** | |
| `0xa39ffb600a98892c386020c0969c72fee04a80e5` | 4.62%-holder impl (Etherscan-cached, stale) | **No — unverified** | |
| `0x43b43317448dc96aa0cea7cca523a7b7aed21ba3` | 4.62%-holder impl (live, current) | **No — unverified** | Confirmed different from cached |
| `0xa8acdd81f46633b69acb6ec5c16ee7e00cc8938d` | 1.87% supply holder | Proxy shell yes / impl **no** (`0x8a47b0f0...`) | admin: `0xe33aa245...` |
| `0x30ea3d7a3b1cbc54b3e4ef028a751de6b7a5ed80` | 0.66% supply holder | Proxy shell yes / impl **no** (`0xdbb56968...`) | admin: `0x929d5b14...` |
| `0xa50eda2c4fc65c3197ede96ba59631cbc9ab8673` | 0.23% supply holder | Proxy shell yes / impl **no** (`0xbc17aa35...`) | admin: `0xe33aa245...` |
| `0x124763985d17ce87d1791015f632dc04fd5bc30f` | 0.05% supply holder | Proxy shell yes / impl **no** (`0x09b33161...`) | admin: `0x9c9f7c65...` |
| `0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0` | 0.09% supply holder | n/a — EIP-7702-delegated EOA, not a contract deployment | Delegates to `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` (unverified) |
| `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` | EIP-7702 delegate target for the 0.09% holder | **No — unverified** | Not itself a proxy (EIP-1967 slot empty) |
| `0x000000000000000000000000000000000000dEaD` | 14.07% supply holder | n/a | Genuine burn address |

---

## Unresolved / gaps

Being explicit about these because each one is a place the audit shouldn't assume "nothing to see":

1. **No historical event-log access.** Every free avenue was tried and exhausted: the supplied Etherscan-V2 API key returns `"Free API access is not supported for this chain"` for BSC on the `account`, `proxy`, `logs`, and `block` modules (only `contract` → `getsourcecode`/`getabi` work on this key's plan for chain 56 — confirmed by the same calls succeeding immediately on chain 1). Public BSC RPC nodes either demand a paid "archive" token for any lookback beyond ~8,000–15,000 blocks (a few hours), rate-limit or flatly reject `eth_getLogs`, or don't implement it at all. BscScan's website itself returned HTTP 403 to automated fetch. **Consequence:** I cannot produce a full grant/revoke history for `DEFAULT_ADMIN_ROLE`, `MINT`, or `INTERN_SYSTEM`. `AccessControl` permits multiple simultaneous holders per role — I confirmed specific candidates currently hold each role via direct `hasRole()` calls, but I cannot prove these are the *only* holders, nor pin down exactly when the Vault's `MINT` grant happened, when `feeRatio` moved from 4%→40.01%, when `buyFeeRatio` moved from 100%→0%, or when the Vault and the 4.62%-holder proxies were upgraded to their current (unverified, discrepant) implementations. A short recent-window scan (~8,000 blocks) found frequent `claim()`-triggered mints but zero admin/role-change events — meaning any of that history sits further back than I could reach.
2. **Every custom implementation in the central-EOA constellation is unverified** — 11 distinct implementation addresses across the Vault (both versions), feeReceiver, the 72.76% holder, the LP holder, the 4.62% holder (both versions), and 4 smaller holder proxies. This is the largest blind spot in this map: the actual rules governing minting, fee custody, and control of ~95% of supply plus effectively all pool liquidity are closed-source bytecode. Nothing here should be assumed benign for that reason alone.
3. **`0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0`** (0.09% of supply) turned out to be an **EIP-7702-delegated EOA** — a plain, private-key-controlled account that has pointed its code execution at `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` (2,725 bytes, unverified, not itself a proxy). This was missed by the initial EIP-1967-only proxy scan and only caught on a second pass while archiving raw bytecode for every unverified address — a reminder that "is this a proxy" checks need to account for EIP-7702 delegation designators (`0xef0100` + address, 23 bytes total) as well as EIP-1967 storage slots. The delegate contract's logic remains unresolved (unverified).
4. **Long-tail holders.** 361,990 total holders; only the top ~14 (≈99.7% of supply) were individually resolved. The remainder is presumed to be ordinary market distribution but wasn't individually checked.
5. **Deployment/creator identity relies on a secondary source.** BscScan's `getcontractcreation` endpoint was blocked by the API plan, so the deployer address comes from GoPlus's `creator_address` field rather than a primary contract-creation trace. It's corroborated (that address independently holds `DEFAULT_ADMIN_ROLE` and matches the constructor's `buyFeeReceiver` argument), but isn't confirmed the same way the rest of this map is.
6. **Possible V1→V2 relationship, unconfirmed on-chain.** Third-party sources (project GitHub, a crypto-media writeup) describe wkeyDAO2 as a "2.0" migration from an earlier `wkeyDAO` token/pool. The target's own verified source contains no reference to any V1 address or migration contract — if such a relationship exists, it would have to live inside the unverified Vault logic (plausible given the Vault's permissionless `claim()` pattern, but not confirmed either way).
7. **Real-world relationship between the two controlling EOAs** (`0xab6f5404...` running the proxy-admin chain, `0x14734534...` holding the token's own `DEFAULT_ADMIN_ROLE`) is unknown — could be the same operator's separate operational keys, or genuinely different parties. Not answerable from on-chain data alone.

---

## Methodology / tooling notes

- Source code and ABI: Etherscan V2 unified API (`contract` module only — other modules unavailable on this key's plan for BSC).
- Live state: direct JSON-RPC (`eth_call`, `eth_getStorageAt` against EIP-1967 slots, `eth_getCode`) against public BSC nodes (bsc-dataseed.binance.org, bsc.publicnode.com), not cached indexer data.
- Recent event logs: `eth_getLogs` against `bsc.publicnode.com`, limited to its non-archive retention window (~8,000–15,000 blocks).
- Cross-checks: DexScreener public API (pool metadata, price, liquidity, age) and GoPlus Security token-security API (holder distribution, LP lock status, tax figures) — both independent of Etherscan/BscScan, used only to corroborate or to surface leads that were then independently verified on-chain.
- Genuineness check: direct bytecode-hash comparison of `mainPair` against a canonical, long-established PancakeSwap V2 pair.
