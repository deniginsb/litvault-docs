# LiteForge Deployment

## Network

| Field | Value |
| --- | --- |
| Network | LitVM LiteForge testnet |
| Chain ID | `4441` |
| Gas token | `zkLTC` |
| RPC | `https://liteforge.rpc.caldera.xyz/http` |
| Explorer | `https://liteforge.explorer.caldera.xyz` |

## Factory

```text
Address: 0xcD839d9107AA91B883234eDC8fc8c0aeEeB815C3
Deploy tx: 0xd06a08e6d86a59d96cead55c1bf41f4a73f838e5ef0d2901e8c3e2ec6cb99cd1
```

## Active native zkLTC vault

```text
Address: 0x9E1F296300C73cF96489E5e5383B0e17c2c2De48
Create tx: 0x64c908b08b28285ffbaa0196db9dd90e33997269f4bc15e1d5d34f1b9a9041dd
```

Config:

- name: LitVault Native zkLTC
- symbol: vzkLTC
- owner: `0x40C2fbE3B879973b79FEa57Bd880Ea9E72786240`
- asset: native zkLTC
- reward mode: `NATIVE_SHARE_PRICE`
- cooldown: `86400`
- minimum deposit: `0.001 zkLTC`
- max TVL: unlimited

## Active InstantUnstakeRouter

```text
Address: 0x7C38be3D441ac964Ea12AcbE7A7F01a67ac0ceA2
Fee: 1% / 100 bps
```

## Public site

```text
https://litvault.tech
```
