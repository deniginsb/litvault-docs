# Multyra Integration

Multyra is a LiteForge-native DeFi hub focused on swap aggregation, bridge access, and liquidity routing.

LitVault's integration path with Multyra is to make vzkLTC easier to use across the LiteForge ecosystem.

## Existing pool

| Field | Value |
| --- | --- |
| Pair | vzkLTC/WETH |
| Pool | `0x148d580D35a8f6A561A6F507E4800b192870D480` |
| Fee tier | `3000` = 0.3% |
| Token0 | vzkLTC |
| Token1 | WETH |

Deni owns LP NFT `#48` for this pool.

## Important pool behavior

The pool can become mispriced because liquidity is thin. If vzkLTC trades far above vault share value, arbitragers can stake zkLTC, mint vzkLTC, and sell into the pool. This drains WETH from LPs, not from the vault.

## Integration direction

The preferred partner integration is not to recreate a DEX in the LitVault frontend. Instead:

```text
Partner app / aggregator
    ↓ quote route
LitVault InstantUnstakeRouter
    ↓ returns instant vzkLTC → zkLTC quote
User exits through partner UI or LitVault UI
```

Partner integrations should call the router for instant vzkLTC → zkLTC exits.
