# Admin CLI

All admin actions must stay in the private CLI.

Admin CLI path:

```text
tools/litvault-admin/
```

Run interactive menu:

```bash
pnpm litvault-admin
```

## Vault commands

The CLI supports vault viewing, reward addition, user position checks, pause/unpause, cooldown updates, metadata updates, ownership transfer, and vault registry export.

## Router commands

The CLI supports router status, add/remove router liquidity, fee updates, partner registration, partner fee updates, blacklist controls, redeem claims, fee withdrawals, and pause/unpause.

## Why CLI-only

Keeping admin functions out of the public frontend reduces accidental user confusion and prevents public pages from looking like owner-only control panels.
