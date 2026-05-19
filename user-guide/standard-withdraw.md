# Standard Withdraw

Standard withdraw uses the vault request-and-claim flow.

## Flow

```text
User has vzkLTC
    ↓
Request withdraw
    ↓
Vault burns/locks shares and creates a withdraw request
    ↓
Wait cooldown
    ↓
Claim zkLTC
```

## Cooldown

The active vault cooldown is:

```text
86400 seconds = 24 hours
```

## Why there is a cooldown

The cooldown gives the vault a structured exit process and allows pending withdrawals to be accounted for separately from liquid assets.

## Pending withdrawals and share price

The active vault tracks pending withdrawals. Pending assets are not treated as freely liquid for new redemptions, so share price calculations use liquid assets rather than simply total assets.
