# SCALE IN

Seat 1 of 6 · Orbit Desk

**Role.** Builds a position in many small orders, never in one big order.

## Rule

Split the target size `Qi` of each market into `N` equal slices and send them one at a time.

```
qk = Qi / N          N = 300+ small orders per market
```

## From the wallet (real data, `data/wallet_events.csv`)

| Market | Units bought (long) | Fills | Window (ET) |
|---|---|---|---|
| MU | 950 | 312 | Dec 6 to 7 |
| AVGO | 1,753 | 610 | Dec 6 to 7 |

Average entry: MU $701.13, AVGO $314.85.

## Output

One line per market for the human reading the desk:

```
SCALE IN | <market> | <units so far> of <target> | avg entry <price>
```

## Limits

- This seat only reports and recommends. It never places an order and never touches keys.
- Slice size and count are inputs, not advice. 300 is what this wallet did; it is not a safe number for your account.
