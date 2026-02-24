# High Win-Rate Stock Pullback Strategy (Pine v6.2)

This repo contains a TradingView **Pine Script v6** strategy focused on:

- long-only stock entries in strong trends,
- pullback + reclaim confirmation,
- win-rate-biased exits,
- earlier invalidation of weak trades.

File:
- `high_winrate_stock_strategy.pine`

## What changed in v6.2

Based on the NVDA trade samples you shared (good hit rate but oversized losing trades), this revision focuses on reducing large losers:

- Keeps ADX via DMI (`ta.dmi`) for compatibility.
- Precomputes `priorHigh = ta.highest(...)` globally for stable historical behavior.
- Adds stricter trend quality:
  - minimum distance above trend EMA,
  - tighter default RSI pullback band,
  - minimum reclaim candle body size vs ATR.
- Adds loss-control logic:
  - hard percentage stop (`hardStopPct`) in addition to ATR stop,
  - quick-fail exit if price cannot hold the entry EMA during the first bars,
  - shorter default max bars in trade.

## Important reality check

No strategy can guarantee 80–90% win rate across all symbols and all market regimes.

This script is designed to improve quality and lower tail-risk on trending stocks, but you still need per-symbol tuning.

## Suggested NVDA-first tuning workflow

1. Start on `1D` timeframe.
2. Keep entries strict first, then loosen only if trade count is too low.
3. Tune in this order:
   - `hardStopPct`: 0.8 → 1.6
   - `quickFailBars`: 2 → 4
   - `Minimum ADX`: 20 → 28
   - `ATR Take Profit Multiplier`: 0.7 → 1.1
   - `ATR Stop Multiplier`: 1.6 → 2.5
4. Evaluate **profit factor + drawdown + net profit**, not just win rate.

## How to run

1. Open TradingView.
2. Open Pine Editor.
3. Paste `high_winrate_stock_strategy.pine`.
4. Click **Add to chart**.
5. Open **Strategy Tester**.

## Notes

- Visual output is BUY/SELL labels only.
- Hidden plots are available in Data Window for debugging.
