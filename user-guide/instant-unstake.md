# Instant Unstake

Instant unstake lets vzkLTC holders exit immediately through the InstantUnstakeRouter.

Instead of waiting for the standard 24-hour cooldown, the router pays zkLTC upfront from its liquidity buffer, charges a fee, then redeems vzkLTC from the vault later.

## Flow

```text
User has vzkLTC
    ↓
Approve router to spend vzkLTC
    ↓
Call instantUnstake
    ↓
Router pays zkLTC immediately from available liquidity
    ↓
Router requests redeem from vault
    ↓
After cooldown, keeper/admin claims redeem back into router liquidity
```

## Fee

The active router fee is currently `1%` (`100 bps`).

Example when share price is 1.0:

```text
1.0 vzkLTC gross value = 1.0 zkLTC
1% fee = 0.01 zkLTC
User receives = 0.99 zkLTC
```

## Liquidity limit

Instant unstake is limited by router available liquidity.

```text
availableLiquidity = router raw balance - reserved fees
```

If the router does not have enough available liquidity, the transaction can revert.
