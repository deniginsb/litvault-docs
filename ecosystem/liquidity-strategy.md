# Liquidity Strategy

LitVault liquidity is split across vault TVL, router liquidity, DEX liquidity, and reserves.

## Responsible bootstrap pattern

A proven testnet bootstrap pattern is:

- Stake a meaningful amount into the vault to lift visible TVL.
- Add separate zkLTC liquidity to the InstantUnstakeRouter via `addLiquidity()`.
- Seed a moderate DEX pool with vzkLTC and WETH.
- Keep native zkLTC reserves for future partners, events, or emergency liquidity.

## Router liquidity

Router liquidity must be added through the router's payable `addLiquidity()` function. A plain native transfer should not be assumed to update router accounting.

Always verify:

- `router.liquidity()`
- router native balance
- `router.availableLiquidity()`
- `router.totalReservedFees()`

## DEX liquidity

When adding full-range vzkLTC/WETH liquidity, match the current pool price rather than a desired target price.

If the pool is dangerously overpriced relative to vault share value, do not add more WETH. Consider rebalancing carefully instead.
