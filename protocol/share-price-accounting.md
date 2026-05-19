# Share Price and Accounting

Share price is one of the most important LitVault concepts.

## Do not use naive totalAssets / totalSupply

The active vault distinguishes between total assets and liquid assets.

- `totalAssets` = all zkLTC in the vault, including assets reserved for pending redeems
- `totalPendingAssets` = assets locked for pending withdraw requests
- `liquidAssets` = assets available for new redemption accounting

The exact conversion should be read from the vault:

```text
convertToAssets(1e18)
```

## Why this matters

If pending withdrawals exist, using totalAssets / totalSupply can overestimate share price.

Example:

```text
totalAssets = 0.112 zkLTC
totalSupply = 0.1 vzkLTC
totalPendingAssets = 0.012 zkLTC
liquidAssets = 0.1 zkLTC

Correct share price = 1.0
Naive totalAssets / totalSupply = 1.12
```

## Current interpretation

When `convertToAssets(1 vzkLTC)` returns `1.0 zkLTC`, staking is currently 1:1 and not producing automatic APY. This is separate from router revenue and DEX LP fees.
