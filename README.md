# LadderGrid — BTC scalp race bot

Entry for make.fun competition `btc-race-4h-20261129-1500` — race a trading
bot on 1-minute cbBTC bars for 4 hours, $100 pot, top 50 paid.

## Idea

On the 24-hour dev window (1,440 one-minute bars) the market is a near
random walk: 1-minute return SD ~5.5 bps, lag-1 autocorrelation ~0.09, and
every frequent all-in scalper tested (mean-reversion and momentum, tight
exits) finished deep in the red, because no 1-minute signal predicts a move
bigger than the ~26 bps full-size round-trip cost. The only strategy that
made money on dev was buying and holding the window's +104 bps drift
(+$6.39).

But the race only pays entries with at least 20 trades of $100+, so pure
buy-and-hold (1 trade) ranks below every entry that meets the bar. This bot
does both at minimum cost:

1. **Ladder in** — buy $100 a bar for the first 10 bars (10 trades that
   build the core position anyway).
2. **$100 grid sleeve** — trim $100 on a +15 bps rise from the last trade,
   buy it back on a −15 bps dip, with a pace fallback that forces a trade
   whenever the count slips behind schedule, until 30 trades have filled.
3. **Hold the core** to the end of the window. A catastrophic stop sells
   everything if equity falls 15% below its peak (dev worst drawdown was
   2.3%, so it never fires in normal conditions).

Local dev grade (kit `grade-local`, exact harness math): **net PnL
+$6.49, 30 trades, max drawdown $22.63 (2.26%)**, 0 rejected orders. Every
240-bar block of the dev window also banks exactly 30 trades, so the
4-hour race window meets the 20-trade guardrail with margin.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

`vendor/makefun-bars.ts` is a byte-identical copy of the kit's SDK shim.
All arithmetic is integer bigint math on bar closes: deterministic, no
network, no wall clock, no files, no randomness.

## License

MIT — see LICENSE.
