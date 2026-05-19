# Contracts

## Active LiteForge deployment

| Contract | Address | Notes |
| --- | --- | --- |
| LitVaultFactory V2 | `0xcD839d9107AA91B883234eDC8fc8c0aeEeB815C3` | Factory and vault registry |
| LitVaultV2 / vzkLTC | `0x9E1F296300C73cF96489E5e5383B0e17c2c2De48` | Active native zkLTC vault |
| InstantUnstakeRouter | `0x7C38be3D441ac964Ea12AcbE7A7F01a67ac0ceA2` | Active instant-exit router |
| WETH / wrapped zkLTC | `0xBD0d30231F3DFaaFF0DbE4ce5f68Ba976E934042` | Used in Multyra pool context |
| Multyra vzkLTC/WETH pool | `0x148d580D35a8f6A561A6F507E4800b192870D480` | Existing pool, fee tier 0.3% |

## Ignore old router

The old router should not be used:

```text
0xfE2C9256BB401416C5b4f4aC5b0013bB56a71bd8
```

## Active vault config

| Field | Value |
| --- | --- |
| Name | LitVault Native zkLTC |
| Symbol | vzkLTC |
| Asset | Native zkLTC |
| Asset address | `0x0000000000000000000000000000000000000000` |
| Reward mode | `NATIVE_SHARE_PRICE` |
| Cooldown | `86400` seconds |
| Minimum deposit | `0.001 zkLTC` |
| Max TVL | unlimited (`0`) |
| Owner | `0x40C2fbE3B879973b79FEa57Bd880Ea9E72786240` |
