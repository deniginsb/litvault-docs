# Private LitPoints Analytics

LitPoints are private internal analytics for Deni. They are not public user points.

## Hard rules

- Do not add LitPoints to the public frontend.
- Do not expose public leaderboard.
- Do not expose public API.
- Do not announce LitPoints to users.
- Do not deploy a LitPoints smart contract.
- Do not deploy Vault V3 for LitPoints.

## Purpose

The private LitPoints CLI helps analyze:

- most active wallets
- largest current vzkLTC holders
- longest holders
- total points per wallet
- estimated points/day
- first stake time
- last activity time
- received/sent/instant-unstaked amounts

## Formula

```text
livePoints = accruedPoints + currentVzkLTCBalance * elapsedSeconds * 100 / 86400
estimatedPointsPerDay = currentVzkLTCBalance * 100
```

## Commands

```bash
cd tools/litvault-admin
pnpm litvault:points:index
pnpm litvault:points:leaderboard --limit 20
pnpm litvault:points:wallet 0x...
pnpm litvault:points:export --format csv
pnpm litvault:points:export --format json
pnpm litvault:points:stats
pnpm litvault:points:verify-balances --limit 20
pnpm litvault:points:exclude 0xPOOL --label new-dex-pool
```

## Internal disclaimer

```text
Internal LitVault analytics only. Not official LitVM rewards. No airdrop guarantee.
```
