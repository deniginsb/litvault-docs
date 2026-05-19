# Fees and Revenue

LitVault has multiple possible value flows, but not all of them are active user yield.

## Base vault stake/unstake

The active vault has no owner fee on regular stake or standard cooldown withdraw.

This means regular vault usage is primarily a TVL/user-acquisition mechanism, not the owner revenue driver.

## InstantUnstakeRouter fee

The main protocol revenue driver is the InstantUnstakeRouter.

- Active fee: `1%`
- Fee applies to the zkLTC asset value quoted from the vault conversion rate
- Fee accrues in the router
- Owner can withdraw accumulated vault fees through the admin CLI

## Partner fees

Partners can be registered with their own fee. Partner fees are accrued and withdrawable without requiring immediate transfer on every user transaction.

## DEX LP fees

The vzkLTC/WETH Multyra pool has a 0.3% fee tier. LPs can earn fees from swaps if their liquidity is used.

DEX pool swaps do not automatically produce router fee. Router fee only happens through the InstantUnstakeRouter path.
