# Orbit Desk

A six-seat desk that studies one real Hyperliquid wallet and writes down how it trades: eight markets (NVDA, GOOGL, MU, AVGO, SPCX, MSTR, BTC, HYPE), stocks and crypto, longs and shorts, built in small orders and cashed out one slice at a time.

Each seat is one instruction file in `agents/`. A host agent (Grok Bot, Claude Code, Cursor, anything that can read a folder and run Python) loads them and reports what each seat sees in the data.

**This repo does not trade.** There is no exchange client, no signer, no execution script, and no place to put a private key. Every seat only reads data and writes a line of text.

## The six seats

| # | Seat | Rule |
|---|---|---|
| 1 | [SCALE IN](agents/scale-in.md) | build each position in hundreds of small orders |
| 2 | [SLICE EXIT](agents/slice-exit.md) | sell in slices too, book profit per slice |
| 3 | [EXIT IN GREEN](agents/exit-in-green.md) | close only above the average entry |
| 4 | [HEDGE THE CARRY](agents/hedge.md) | leftover short covered by spot, delta about zero |
| 5 | [HOLDS THE REST](agents/holds.md) | report what is still open and how big it is |
| 6 | [SIZE CAP](agents/size-cap.md) | one market never above 25% of the account |

## Layout

```
agents/        six seat files
data/          wallet_events.csv: the wallet's fills, grouped by market and direction
scripts/       wallet_streak.py (read-only, live), orbit_sim.py (illustrative simulation)
SETUP.md       how to load the desk into a host agent
```

## Run it

```
python3 scripts/orbit_sim.py
python3 scripts/wallet_streak.py 0xccf135ab352d561a15eb7be2a243cc4fcb7f0ab1 --since 2026-10-01
```

`wallet_streak.py` calls the public Hyperliquid info endpoint (`userFillsByTime`). It needs no key and sends no orders. Python 3 standard library only.

## What is real and what is not

**Real: the wallet.** `0xccf135ab352d561a15eb7be2a243cc4fcb7f0ab1`, Hyperliquid, Dec 3 to 17 2026. After his last losing close (Dec 3, 3:11 PM ET, -$523.97) he made 2,470 closing fills in a row with no loss, for $343,810.14 of closed PnL before fees. Open positions are a snapshot from Dec 19, 7:38 AM ET and move every minute.

- `data/wallet_events.csv` is grouped, and prices and PnL are rounded. Summing its rows gives $343,809 and averages can differ from the exact-fill figures by a cent. The exact total comes from the raw fills, which `wallet_streak.py` fetches.
- Before that streak the wallet **did** lose: Oct 29 to Nov 21 had 93 losing closes out of 631, and Nov 21 to Dec 3 had 10. "No losses" describes the 14 days after Dec 3, nothing else.
- The wallet holds about $4.92 million in open positions on about $360K of equity, roughly 13.7x. The closes in a row say nothing about the risk in that open book.

**Not real: the $100 run.** `scripts/orbit_sim.py` is an illustrative simulation (seed 5309): 126 trades, 21 losses, 105 wins. Win sizes are random weights scaled so the run ends at exactly $100 to $2,841.77. It is not a backtest, it is not made from market prices, and it is not evidence that the rules make money.

## Not financial advice

Nothing here is a recommendation. Do not copy a wallet's sizing. If you connect this to anything that can place orders, that is your decision and your risk.

## License

MIT. See `LICENSE`.
