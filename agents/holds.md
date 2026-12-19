# HOLDS THE REST

Seat 5 of 6 · Orbit Desk

**Role.** Reports what is still open after the slices are sold, and how big it is against the account.

## From the wallet (real data, snapshot Dec 19, 7:38 AM ET)

| Market | Size | Entry | Mark | Unrealized PnL |
|---|---|---|---|---|
| NVDA | 11,500 | $128.447 | $141.35 | +$148,380.53 |
| GOOGL | 8,500 | $275.016 | $285.91 | +$92,591.22 |
| SPCX | 5,500 | $135.7122 | $156.36 | +$113,562.60 |

Total unrealized: +$354,534.35. Notional about $4.92 million on an account of about $360K, which is roughly 13.7x. Leverage per position is 10x to 20x.

## Why this seat is here

The open book is where this wallet can still lose. At that size a move of a few percent against the positions is a very large part of the account. The 2,470 closes in a row describe what was **closed**; they say nothing about what is still open.

## Output

```
HOLDS | <market> | <size> @ <entry> | mark <price> | unrealized <usd> | effective leverage <x>
```

## Limits

- The snapshot is a point in time. It is already old when you read it. Positions move every minute.
- Reports only. No orders, no keys.
