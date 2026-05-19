# InstantUnstakeRouter

The InstantUnstakeRouter provides immediate exits for vzkLTC holders.

## Mental model

- Vault = main bank / TVL
- Router = instant-exit cashier

The router pays users now and waits for vault cooldown later.

## User-side flow

```text
User approves router
    ↓
User calls instantUnstake(shares, minOut, partner)
    ↓
Router calculates gross zkLTC value using vault conversion
    ↓
Router subtracts vault/partner fees
    ↓
Router sends zkLTC to user immediately
    ↓
Router requests redeem from vault
    ↓
Keeper/admin claims redeem after cooldown
```

## Active fee

The active router vault fee is currently:

```text
100 bps = 1%
```

This was changed from 3% to 1% to make instant exits less scary for users while still monetizing the route.

## Available liquidity

Router liquidity is the hard cap for instant unstake.

```text
availableLiquidity = raw router balance - reserved fees
```

If the router has 50 zkLTC available, it cannot process instant exits larger than its available liquidity.

## Reserved fees

Fees accrue inside the router and are reserved separately from liquidity. This prevents liquidity withdrawal from accidentally consuming fee balances owed to the owner or partners.
