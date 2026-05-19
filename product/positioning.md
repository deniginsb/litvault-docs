# What LitVault Is

LitVault is a liquid zkLTC vault and instant-exit layer for the LitVM LiteForge testnet.

Users deposit native zkLTC and receive vzkLTC shares. These shares represent a claim on vault assets. When vault assets increase through rewards or other supported sources, the value of each vzkLTC share can increase through the vault share price.

LitVault also includes an InstantUnstakeRouter. The router provides fronted liquidity so users can exit vzkLTC to zkLTC immediately instead of waiting for the standard cooldown, subject to available router liquidity and fees.

## Product positioning

LitVault should be described as:

- a liquid zkLTC vault
- a vzkLTC receipt-share system
- an instant-exit router for vzkLTC holders
- a DeFi primitive for LitVM LiteForge
- an independent builder MVP

LitVault should not be described as:

- official LitVM staking
- validator staking
- guaranteed yield
- guaranteed airdrop
- audited production infrastructure
- an official LitVM reward program

## Core user flow

```text
Connect wallet
    ↓
Switch to LitVM LiteForge
    ↓
Deposit zkLTC
    ↓
Receive vzkLTC shares
    ↓
Choose exit path
    ├─ Standard withdraw: request → wait cooldown → claim
    └─ Instant unstake: router pays zkLTC immediately if liquidity is available
```

## Why vzkLTC matters

vzkLTC is a transferable receipt token. It gives the vault a composable surface for LitVM DeFi:

- users can hold it as a liquid vault share
- DEX pools can support vzkLTC liquidity
- routers and partners can quote instant exits
- analytics can track vzkLTC holder activity off-chain
