# LitVault Docs

LitVault is an independent DeFi MVP on LitVM LiteForge testnet. It provides a simple liquid zkLTC vault where users deposit testnet zkLTC, receive transferable vzkLTC shares, and choose between standard cooldown withdrawals or an instant-exit router.

> LitVault is an independent builder project. It is not official LitVM staking, not validator staking, not audited, and does not promise any airdrop or guaranteed yield.

## What LitVault does

- Stake native zkLTC into a deployed LitVault V2 vault.
- Receive vzkLTC receipt shares.
- Redeem through a standard 24-hour cooldown flow.
- Exit instantly through a liquidity-backed InstantUnstakeRouter when router liquidity is available.
- Support ecosystem integrations such as DEX liquidity and partner routing.

## Live app

- Website: https://litvault.tech
- Network: LitVM LiteForge testnet
- Chain ID: `4441`
- Gas token: `zkLTC`

## Core contracts

| Component | Address |
| --- | --- |
| LitVaultFactory V2 | `0xcD839d9107AA91B883234eDC8fc8c0aeEeB815C3` |
| LitVault V2 / vzkLTC | `0x9E1F296300C73cF96489E5e5383B0e17c2c2De48` |
| InstantUnstakeRouter | `0x7C38be3D441ac964Ea12AcbE7A7F01a67ac0ceA2` |
| Multyra vzkLTC/WETH pool | `0x148d580D35a8f6A561A6F507E4800b192870D480` |

## Start here

- New users: read [User Guide](user-guide/overview.md)
- Builders/partners: read [Partner Integration](builders/partner-integration.md)
- Protocol readers: read [Protocol Architecture](protocol/architecture.md)
- Admin/operators: read [Admin Operations](operations/admin-cli.md)
