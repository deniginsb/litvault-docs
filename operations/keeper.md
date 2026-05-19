# Keeper: claimRedeem

The router requests redemption from the vault after instant unstake. After the vault cooldown passes, the keeper/admin claims the redeem so zkLTC returns to router liquidity.

## Commands

```bash
cd tools/litvault-admin
pnpm litvault:claim-redeem --dry-run
pnpm litvault:claim-redeem
pnpm litvault:claim-redeem --index 0
```

## Flow

```text
Router has pending redeem
    ↓
Keeper checks claimable timestamp
    ↓
If ready, keeper calls claimRedeem(index)
    ↓
zkLTC returns to router
    ↓
Router liquidity is restored
```

## Claim log

Claim results are written to:

```text
deployments/litvault-v2/claim-log.json
```
