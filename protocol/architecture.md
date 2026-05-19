# Protocol Architecture

LitVault consists of three main protocol components:

1. LitVaultFactory V2
2. LitVaultV2 / vzkLTC vault
3. InstantUnstakeRouter

## High-level architecture

```text
LitVaultFactory V2
    ↓ creates/tracks
LitVaultV2 vault
    ↓ accepts deposits
zkLTC → vzkLTC shares
    ↓ optional fast exit
InstantUnstakeRouter
```

## Component roles

### LitVaultFactory V2

The factory records vault deployments and metadata. It supports multiple vaults, but the public LitVault website currently focuses on one active native zkLTC vault.

### LitVaultV2

The active vault accepts native zkLTC, mints vzkLTC shares, handles standard withdraw requests, and calculates share value.

### InstantUnstakeRouter

The router is a standalone liquidity provider for users who want to exit immediately. It does not modify the vault. It fronts zkLTC liquidity, charges a fee, and later redeems vzkLTC from the vault after cooldown.

## Public frontend rule

The public frontend is user-flow only:

- view vault
- stake
- standard withdraw
- claim withdraw
- instant unstake
- partner/ecosystem info

Admin functions must remain in the CLI and must not be exposed in the public frontend.
