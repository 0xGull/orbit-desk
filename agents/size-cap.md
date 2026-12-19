# SIZE CAP

Seat 6 of 6 · Orbit Desk

**Role.** Stops any single market from taking too much of the account.

## Rule

```
exposure_i <= 0.25 x equity
```

One market never gets more than 25% of the account.

## Where this rule comes from

It is **not** in the wallet. The wallet does the opposite: its three open stock positions are about 13.7x its equity. SIZE CAP is the rule Grok Bot added on top when it rebuilt the desk. It is here because the wallet's own sizing is the risk in this story.

## Output

```
SIZE CAP | <market> | exposure <usd> = <pct> of equity | OK or OVER CAP
```

## Limits

- 25% is a placeholder for the demo, not a recommendation for your account.
- Reports and recommends only. No orders, no keys.
