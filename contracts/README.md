# Contract source archive — wkeyDAO2 (BSC)

Raw source code and (where unverified) raw bytecode for every address resolved
in [`reports/bsc/wkeydao2-0xe0a281de.md`](../reports/bsc/wkeydao2-0xe0a281de.md).
That report is the narrative — this directory is the primary evidence: every
`.sol` file here is exactly what BscScan returned for `getsourcecode`, unedited,
and every `bytecode.hex` is the exact runtime bytecode read live via `eth_getCode`
at the time of mapping (2026-08-15, BSC blocks ≈116,119,699–116,131,000).

Folders are numbered in the same order the main report presents them: `00` is
the target, `1x` is the downstream graph (what the target depends on), `2x`–`4x`
is the upstream graph (what holds power over the target), `50` covers the two
controlling EOAs that have no code at all.

Each verified contract's folder preserves the original import path structure
from BscScan's multi-file source (e.g. `node_modules/@openzeppelin/...`) plus
a `_METADATA.json` with compiler version, optimization settings, license, and
constructor arguments. Each unverified address's folder has a `NOTICE.md`
explaining what's missing and a `bytecode.hex` with the raw runtime code.

| Address | Role | Source | Path |
|---|---|---|---|
| `0xe0a281deff5c9d8d67af09d39340e134ac81b82e` | **TARGET** — the wkeyDAO2 token contract itself | Verified (5 files) | [`00-TARGET-wkeyDAO2/`](./00-TARGET-wkeyDAO2/) |
| `0xb720ea2a201c03578cca05191e8b4ab859704cfe` | Downstream — `mainPair`, genuine PancakeSwap V2 pair (byte-identical to canonical reference pair — see main report) | Verified (1 file) | [`10-downstream-mainPair-PancakePair/`](./10-downstream-mainPair-PancakePair/) |
| `0x55d398326f99059fF775485246999027B3197955` | Downstream — pair's other side, canonical Binance-Peg BSC-USD | Verified (1 file) | [`11-downstream-USDT-BEP20USDT/`](./11-downstream-USDT-BEP20USDT/) |
| `0xea52fe6730078b5a55c26971ec3351eba873aa91` | Downstream — `feeReceiver`, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`12-downstream-feeReceiver-proxy/`](./12-downstream-feeReceiver-proxy/) |
| `0x117a36f86ea3a277588503347c8b578f2780bba8` | Downstream — feeReceiver's live implementation logic | **UNVERIFIED** (13,263 bytes) | [`13-downstream-feeReceiver-implementation-UNVERIFIED/`](./13-downstream-feeReceiver-implementation-UNVERIFIED/) |
| `0x929d5b145f0b90fa438ebf630429825281bfa181` | Downstream — `ProxyAdmin` controlling feeReceiver's upgrades | Verified (14 files) | [`14-downstream-feeReceiver-ProxyAdmin/`](./14-downstream-feeReceiver-ProxyAdmin/) |
| `0xac1ace3c20d6772436c9fc79d07b802c03e313cc` | Upstream — **the Vault**, holds `MINT` role on target, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`20-upstream-VAULT-proxy-MINT-role-holder/`](./20-upstream-VAULT-proxy-MINT-role-holder/) |
| `0x7951881bf88c8f6ad205dfa5c322beffb10c6094` | Upstream — Vault implementation per **Etherscan's cached pointer** (stale — differs from live) | **UNVERIFIED** (7,283 bytes) | [`21-upstream-VAULT-implementation-ETHERSCAN-CACHED-UNVERIFIED/`](./21-upstream-VAULT-implementation-ETHERSCAN-CACHED-UNVERIFIED/) |
| `0xf26a1c02cae586306437515d396ccda6bcc42f3a` | Upstream — Vault implementation actually in the **EIP-1967 slot right now** | **UNVERIFIED** (8,466 bytes, confirmed different bytecode hash from the cached one) | [`22-upstream-VAULT-implementation-LIVE-UNVERIFIED/`](./22-upstream-VAULT-implementation-LIVE-UNVERIFIED/) |
| `0xe33aa245b3d74d4117caa00564ac55d5fa2b99cb` | Upstream — `ProxyAdmin` controlling Vault + the 4.62%, 1.87%, and 0.23% holder proxies | Verified (14 files) | [`23-upstream-ProxyAdmin-for-Vault-and-two-holders/`](./23-upstream-ProxyAdmin-for-Vault-and-two-holders/) |
| `0x9c9f7c6526146a6fba69e5451b9e9f47783c3155` | Upstream — `ProxyAdmin` controlling the 72.76% holder + the LP-token holder + the 0.05% holder | Verified (14 files) | [`24-upstream-ProxyAdmin-for-72pct-holder-and-LP-holder/`](./24-upstream-ProxyAdmin-for-72pct-holder-and-LP-holder/) |
| `0x92c5ff8f197f668ba44ecbf4bd16a66853c2ea4e` | Upstream — holds **72.76%** of total token supply, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`30-upstream-holder-72.76pct-supply-proxy/`](./30-upstream-holder-72.76pct-supply-proxy/) |
| `0xc4d966b76df79a359bb2e45ae7268d58826a6a4d` | Upstream — implementation behind the 72.76% supply holder | **UNVERIFIED** (5,512 bytes) | [`31-upstream-holder-72.76pct-implementation-UNVERIFIED/`](./31-upstream-holder-72.76pct-implementation-UNVERIFIED/) |
| `0xaa20cbf7fe90f131033731c8b6d6b507d8a21dec` | Upstream — holds **99.999%** of mainPair's LP tokens (not locked), `TransparentUpgradeableProxy` shell | Verified (14 files) | [`32-upstream-LP-holder-99.999pct-proxy/`](./32-upstream-LP-holder-99.999pct-proxy/) |
| `0x957049a029d53582e0cb3ab5a5c45adee3922a5c` | Upstream — implementation behind the LP-token holder | **UNVERIFIED** (16,233 bytes) | [`33-upstream-LP-holder-implementation-UNVERIFIED/`](./33-upstream-LP-holder-implementation-UNVERIFIED/) |
| `0x14dbddb81e56bff3339438261f49d8a5d45f2ef4` | Upstream — holds **4.62%** of total token supply, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`34-upstream-holder-4.62pct-supply-proxy/`](./34-upstream-holder-4.62pct-supply-proxy/) |
| `0xa39ffb600a98892c386020c0969c72fee04a80e5` | Upstream — 4.62%-holder implementation per **Etherscan's cached pointer** (stale — differs from live) | **UNVERIFIED** (8,669 bytes) | [`35-upstream-holder-4.62pct-implementation-ETHERSCAN-CACHED-UNVERIFIED/`](./35-upstream-holder-4.62pct-implementation-ETHERSCAN-CACHED-UNVERIFIED/) |
| `0x43b43317448dc96aa0cea7cca523a7b7aed21ba3` | Upstream — 4.62%-holder implementation actually in the **EIP-1967 slot right now** | **UNVERIFIED** (9,209 bytes, confirmed different bytecode hash from the cached one) | [`36-upstream-holder-4.62pct-implementation-LIVE-UNVERIFIED/`](./36-upstream-holder-4.62pct-implementation-LIVE-UNVERIFIED/) |
| `0xa8acdd81f46633b69acb6ec5c16ee7e00cc8938d` | Upstream — holds **1.87%** of total token supply, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`37-upstream-holder-1.87pct-supply-proxy/`](./37-upstream-holder-1.87pct-supply-proxy/) |
| `0x8a47b0f08cd58e58a550fcbc205e179eb679afa9` | Upstream — implementation behind the 1.87% supply holder | **UNVERIFIED** (12,945 bytes) | [`38-upstream-holder-1.87pct-implementation-UNVERIFIED/`](./38-upstream-holder-1.87pct-implementation-UNVERIFIED/) |
| `0x30ea3d7a3b1cbc54b3e4ef028a751de6b7a5ed80` | Upstream — holds **0.66%** of total token supply, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`39-upstream-holder-0.66pct-supply-proxy/`](./39-upstream-holder-0.66pct-supply-proxy/) |
| `0xdbb5696806ac2e5427eebc1fd72b0b630a513253` | Upstream — implementation behind the 0.66% supply holder | **UNVERIFIED** (16,389 bytes) | [`40-upstream-holder-0.66pct-implementation-UNVERIFIED/`](./40-upstream-holder-0.66pct-implementation-UNVERIFIED/) |
| `0xa50eda2c4fc65c3197ede96ba59631cbc9ab8673` | Upstream — holds **0.23%** of total token supply, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`41-upstream-holder-0.23pct-supply-proxy/`](./41-upstream-holder-0.23pct-supply-proxy/) |
| `0xbc17aa354f573103df4494eee265563d30272d9e` | Upstream — implementation behind the 0.23% supply holder | **UNVERIFIED** (10,439 bytes) | [`42-upstream-holder-0.23pct-implementation-UNVERIFIED/`](./42-upstream-holder-0.23pct-implementation-UNVERIFIED/) |
| `0x124763985d17ce87d1791015f632dc04fd5bc30f` | Upstream — holds **0.05%** of total token supply, `TransparentUpgradeableProxy` shell | Verified (14 files) | [`43-upstream-holder-0.05pct-supply-proxy/`](./43-upstream-holder-0.05pct-supply-proxy/) |
| `0x09b33161bd1461033cf1733546c383a05216c764` | Upstream — implementation behind the 0.05% supply holder | **UNVERIFIED** (21,990 bytes) | [`44-upstream-holder-0.05pct-implementation-UNVERIFIED/`](./44-upstream-holder-0.05pct-implementation-UNVERIFIED/) |
| `0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0` | Upstream — holds **0.09%** of total supply. **Not a proxy — an EIP-7702-delegated EOA** (23-byte `0xef0100...` designator) delegating to `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` | n/a (EOA) / delegate **UNVERIFIED** (2,725 bytes) | [`45-upstream-holder-0.09pct-standalone-UNVERIFIED-not-a-proxy/`](./45-upstream-holder-0.09pct-standalone-UNVERIFIED-not-a-proxy/) |
| `0x14734534efc59d3dcdbecccfe79c74fda0e124a8` | `buyFeeReceiver` / deployer / `DEFAULT_ADMIN_ROLE` holder / `INTERN_SYSTEM` holder | n/a — plain EOA, no code | [`50-EOAs-no-code/`](./50-EOAs-no-code/) |
| `0xab6f54048d890d1fdc04ff6545547fd371cf949c` | **Central authority** — owns all 3 `ProxyAdmin`s above; holds no role on the target itself | n/a — plain EOA, no code | [`50-EOAs-no-code/`](./50-EOAs-no-code/) |

## What's genuinely missing

12 distinct implementation/logic addresses in this graph are **unverified**
(bytecode only — see each folder's `NOTICE.md` and `bytecode.hex`), covering
essentially all of the actual custom business logic in the upstream
constellation: what triggers minting, what the fee receiver does with
proceeds, and what governs the contracts holding ~95% of supply and ~100% of
the pool's LP tokens. Only the generic, standard scaffolding — proxy shells,
`ProxyAdmin`s, the PancakeSwap pair, the USDT token — is open source. No
decompilation was attempted; the raw bytecode is provided as-is for whoever
picks this up next.

See the main report for live on-chain state (role holders, fee ratios, proxy
implementations, LP lock status) and the full gaps list.
