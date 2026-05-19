# Frontend Integration Notes

LitVault frontend is React + Vite + wagmi + RainbowKit.

## Important rules

- Use React/Vite imports for Vercel Analytics and Speed Insights, not Next.js imports.
- Do not add admin functions to public UI.
- Do not add a public LitPoints tab unless explicitly approved later.
- Do not expose private analytics or admin routes in frontend.

## LitVM RPC note

Some browser/headless environments can have issues with LitVM RPC reads. Node.js viem/ethers reads are often more reliable for verification scripts.

## Public frontend scope

Allowed:

- Home
- Stake
- Unstake
- Instant unstake
- Partners
- Public contract links
- Public social links

Not allowed without explicit approval:

- Add reward admin UI
- Router liquidity admin UI
- Fee controls
- Partner registration controls
- Private LitPoints dashboard
- Public leaderboard
