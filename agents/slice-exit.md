# SLICE EXIT

Seat 2 of 6 · Orbit Desk

**Role.** Cashes a position out one slice at a time instead of closing it in one go.

## Rule

Sell the position in small pieces over days. Each piece books its own profit against the average entry `Pi`.

```
PnLk = qk x (Pk - Pi)
```

## From the wallet (real data, `data/wallet_events.csv`)

| Market | Units sold | Closing fills | Window (ET) | Average exit |
|---|---|---|---|---|
| MU | 950 | 325 | Dec 9 to 14 | $757.53 |
| AVGO | 1,753 | 322 | Dec 11 to 16 | $357.19 |

Per unit: MU +$56.40 (+8.0%), AVGO +$42.34 (+13.4%).

## Output

```
SLICE EXIT | <market> | sold <units> of <units> | slice pnl <usd> | avg exit <price>
```

## Limits

- Reports and recommends only. No orders, no keys.
- Closed PnL in the data is before fees.
