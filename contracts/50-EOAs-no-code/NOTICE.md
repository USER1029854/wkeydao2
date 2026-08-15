# Controlling EOAs — no source applies (plain externally-owned accounts)

These two addresses hold real power over the target but are **not contracts**
— `eth_getCode` returns `0x` (empty) for both. There is no source code to
retrieve; they are controlled by whoever holds the corresponding private key.

## `0x14734534efc59d3dcdbecccfe79c74fda0e124a8`
- Deployer of the target contract (per GoPlus `creator_address`, corroborated
  by matching the constructor's `_buyFeeReceiver` argument).
- Currently holds `DEFAULT_ADMIN_ROLE` on the target (confirmed live via
  `hasRole`) — controls `setMainPair`, `setFeeReceiver`, `setBuyFeeReceiver`,
  `setRatio` directly, no timelock, no multisig.
- Currently holds `INTERN_SYSTEM` (fee-exempt when trading against `mainPair`).
- Configured as `buyFeeReceiver` (currently receives nothing since
  `buyFeeRatio` = 0%, but this same address controls that ratio and could
  raise it at will).

## `0xab6f54048d890d1fdc04ff6545547fd371cf949c`
- The **central authority** of the whole upstream constellation described in
  the main report: `owner()` of all three `ProxyAdmin` contracts
  (`0xe33aa245...`, `0x929d5b14...`, `0x9c9f7c65...`), which together
  administer the Vault, the feeReceiver, and 6 of the largest token/LP
  holders.
- Confirmed to hold **no role at all** on the target contract itself
  (`hasRole` checked live for `DEFAULT_ADMIN_ROLE`, `MINT`, and
  `INTERN_SYSTEM` — all `false`). Its power is entirely indirect, via
  proxy-admin ownership, and would never surface from reading the target's
  own source.
- No multisig, no timelock — a bare EOA sits at the top of this entire chain.

See the main report (`reports/bsc/wkeydao2-0xe0a281de.md`) for the full
authority graph these two addresses sit in.
