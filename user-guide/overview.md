# User Guide Overview

LitVault has three main user actions:

1. Stake zkLTC and receive vzkLTC.
2. Withdraw normally through the vault cooldown.
3. Instantly unstake through the router when liquidity is available.

## Quick flow

```text
User wallet
    ↓ deposit zkLTC
LitVault V2
    ↓ mints
vzkLTC shares
    ↓
Standard withdraw or instant unstake
```

## Before using LitVault

Make sure you have:

- an EVM wallet such as MetaMask, Rabby, OKX Wallet, Coinbase Wallet, Trust Wallet, or WalletConnect
- LitVM LiteForge network added
- testnet zkLTC for gas and deposits
- a fresh testnet wallet, recommended
