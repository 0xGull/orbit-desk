# HOLDS THE REST

Seat 5 of 6 · Orbit Desk

**Role.** Reports what is still open after the slices are sold, and how big it is against the account.

## From the wallet (real data, snapshot Dec 18, 6:50 PM ET)

| Market | Size | Entry | Mark | Unrealized PnL |
|---|---|---|---|---|
| NVDA | 11,500 | $128.447 | $141.425 | +$149,300.53 |
| GOOGL | 8,500 | $275.016 | $284.32 | +$78,906.22 |
| SPCX | 5,500 | $135.7122 | $154.485 | +$103,442.60 |

Total unrealized: +$331,649.35. Notional about $4.89 million on an account of about $337K, which is roughly 14.5x. Leverage per position is 10x to 20x.

## Why this seat is here

The open book is where this wallet can still lose. At that size a move of a few percent against the positions is a very large part of the account. The 2,470 closes in a row describe what was **closed**; they say nothing about what is still open.

## Output

```
HOLDS | <market> | <size> @ <entry> | mark <price> | unrealized <usd> | effective leverage <x>
```

## Limits

- The snapshot is a point in time. It is already old when you read it. Positions move every minute.
- Reports only. No orders, no keys.
