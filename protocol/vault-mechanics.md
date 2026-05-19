# Vault Mechanics

The vault follows a receipt-share model.

## Deposit

When a user deposits zkLTC, the vault mints vzkLTC shares.

```text
deposit zkLTC → mint vzkLTC
```

The number of shares depends on the current vault conversion rate.

## Share token

vzkLTC represents a claim on vault assets. It is transferable and can be held, sent, sold, or used in ecosystem integrations.

## Reward-bearing model

The active vault uses `NATIVE_SHARE_PRICE` mode. In this model, rewards can increase vault assets and therefore increase share value.

```text
Vault assets increase
    ↓
Share price increases
    ↓
Each vzkLTC can redeem more zkLTC
```

## Important limitation

If no rewards or yield source are added to the vault, share price may remain around 1.0. LitVault should not be described as guaranteed APY.

## Standard withdraw

Withdrawals use request and claim:

```text
requestRedeem(shares, receiver, owner)
    ↓
wait cooldown
    ↓
claim withdraw
```
