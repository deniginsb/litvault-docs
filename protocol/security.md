# Security Model

LitVault is a testnet MVP and should be treated accordingly.

## Security boundaries

- Use a fresh testnet wallet.
- Do not send mainnet funds.
- Do not treat LitVault as audited production infrastructure.
- Admin functionality is intentionally kept out of the public frontend.

## Contract-level controls

The vault/router owner can perform admin operations such as:

- pause/unpause
- update cooldown within contract limits
- add rewards
- manage router liquidity
- set router fees
- register/blacklist partners
- withdraw accrued router fees

## Public frontend safety rule

Public site must not include admin buttons for reward addition, router liquidity management, fee changes, partner registration, blacklist controls, or ownership transfer.

## Operational risks

- RPC instability can affect reads.
- Thin DEX liquidity can cause price distortion.
- Router instant exits can fail if liquidity is insufficient.
- Pending withdrawals can affect share price calculations.
