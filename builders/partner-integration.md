# Partner Integration

Partners can integrate LitVault by using the InstantUnstakeRouter as an instant-exit liquidity source.

## Integration idea

```text
User has vzkLTC
    ↓
Partner app requests quote
    ↓
LitVault router returns instant exit quote
    ↓
User approves/spends vzkLTC
    ↓
Router pays zkLTC immediately
```

## Active addresses

| Component | Address |
| --- | --- |
| Vault / vzkLTC | `0x9E1F296300C73cF96489E5e5383B0e17c2c2De48` |
| InstantUnstakeRouter | `0x7C38be3D441ac964Ea12AcbE7A7F01a67ac0ceA2` |
| Chain ID | `4441` |
| RPC | `https://liteforge.rpc.caldera.xyz/infra-partner-http` |
| Explorer | `https://liteforge.explorer.caldera.xyz` |

## Minimal router functions

Partners typically need:

```solidity
quoteInstantUnstake(uint256 shares, address partner)
instantUnstake(uint256 shares, uint256 minZkLTCOut, address partner)
partners(address partner)
availableLiquidity()
accumulatedPartnerFees(address partner)
withdrawPartnerFee(address partner, address to)
```

## Minimal vault functions

Partners typically need:

```solidity
balanceOf(address account)
allowance(address owner, address spender)
approve(address spender, uint256 amount)
convertToAssets(uint256 shares)
sharePrice()
totalAssets()
symbol()
name()
```

## Partner registration

A partner must be registered by the router owner before it can earn partner fees. This is handled through the private admin CLI.
