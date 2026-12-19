# EXIT IN GREEN

Seat 3 of 6 · Orbit Desk

**Role.** Allows a close only when the price is above the average entry.

## Rule

```
close allowed only if  Pt > Pi
```

`Pt` is the current price, `Pi` is the average entry of the open position. If the price is below the entry, the answer is HOLD, not SELL.

## From the wallet (real data, `data/wallet_events.csv`)

| Market | Average entry | First exit | First exit vs entry |
|---|---|---|---|
| MU | $701.13 | $727.17 | +3.7% |
| AVGO | $314.85 | $345.86 | +9.8% |

In the 14 days after his last losing close (Dec 3, 3:11 PM ET) not one of his 2,470 closing fills was negative.

## What this rule does not mean

It does not mean the wallet never lost: before that streak it had many losing closes. And holding a position that is below its entry is a risk, not a rule that keeps you safe. This seat describes what the wallet did. It is not a promise.

## Output

```
EXIT IN GREEN | <market> | price <Pt> vs entry <Pi> | SELL or HOLD
```

## Limits

- Reports and recommends only. No orders, no keys.
