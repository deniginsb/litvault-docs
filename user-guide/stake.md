# Stake zkLTC

Staking deposits native zkLTC into the active LitVault V2 vault and mints vzkLTC shares to your wallet.

## Flow

```text
Enter zkLTC amount
    ↓
Confirm wallet transaction
    ↓
Vault receives zkLTC
    ↓
Vault mints vzkLTC to user
    ↓
User holds vzkLTC shares
```

## What you receive

You receive vzkLTC, a receipt-share token for the vault.

At a 1.0 share price:

```text
1 zkLTC deposited ≈ 1 vzkLTC minted
```

If the share price changes, the minted shares are calculated by the vault based on the current conversion rate.

## Important notes

- The active vault minimum deposit is `0.001 zkLTC`.
- vzkLTC is transferable.
- Selling or transferring vzkLTC means transferring your claim on vault assets.
