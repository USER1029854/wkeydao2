# EIP-7702 delegated EOA — not a standard proxy, not a standard contract

Address: `0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0`

Role: Upstream — holds 0.09% of total wkeyDAO2 supply.

## Correction to initial classification

This address has only **23 bytes** of on-chain code:

```
0xef0100490aac77c960b0569c8e446ac7e12490bd44ca1d
```

`0xef0100` is the **EIP-7702 delegation designator** prefix (account abstraction:
an EOA can point its code execution at another address while remaining an EOA
— it still has a private key and can be used to send ordinary transactions).
It is **not** an EIP-1967 proxy, which is why the earlier admin/implementation
storage-slot probe (looking for the EIP-1967 slots) reported "not a proxy" —
that check doesn't apply to this delegation mechanism. This was found only on
a second pass while saving raw bytecode for the record; it's flagged here
explicitly because it's exactly the kind of thing an admin/implementation-slot
scan alone will miss.

Decoding the trailing 20 bytes gives the delegate target:

**`0x490aac77c960b0569c8e446ac7e12490bd44ca1d`**

- 2,725 bytes of bytecode, **not itself a proxy** (its own EIP-1967 implementation slot is zero).
- **Unverified** — no published source. See `delegate_0x490aac77_bytecode.hex` in this directory.

## What this means

Whoever holds the private key for `0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0`
controls both (a) ordinary transactions from that EOA and (b) can presumably
re-point or clear the delegation at will (EIP-7702 delegations are set by the
EOA's own signed authorization) — this is a materially different control
surface than a normal contract holding this balance, and wasn't part of the
proxy/ProxyAdmin constellation identified elsewhere in this map. The delegate
contract's actual logic is unverified and unresolved.

[BscScan](https://bscscan.com/address/0x9b509ab2d99421a9da69773b9d5bda2fbcd0edc0#code)
