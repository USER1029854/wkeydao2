# wkeydao2

Contract security mapping reports produced ahead of audits.

Each report resolves the full downstream/upstream dependency and authority
graph for a given target contract: what it depends on, what holds power
over it, proxy resolution to real implementations, and live on-chain state
(current role holders, proxy implementations, balances) alongside source.

Reports live under `reports/<chain>/`.
