# MT5 Server Day Clock

A free, open-source MetaTrader 5 indicator that shows your **broker server time**, your local time, the offset between them, and a countdown to the **next server day** and to the weekly close. Daily loss limits on prop-style accounts usually reset at broker server midnight, not at your local midnight, so this panel shows which day a late trade counts to.

Single file: [`SpectarServerDayClock.mq5`](SpectarServerDayClock.mq5). Read-only: it opens, modifies or closes nothing. No DLLs, no web requests.

![Panel on a chart](screenshot.png)

## How it works

- Reads the server time from the terminal and your local time from your computer, and shows the offset in hours.
- Counts down to the next server midnight, when a daily limit usually starts a new day. Check the exact reset time in your own firm's rules.
- Counts down to the weekly close you enter, with an optional alert a few minutes before it.

## Installation

1. In MetaTrader 5, open **File > Open Data Folder** and go to `MQL5\Indicators\`.
2. Copy `SpectarServerDayClock.mq5` there, open it in MetaEditor and press **Compile** (F7).
3. Drag the indicator onto any chart.

## Inputs

| Input | Meaning |
|---|---|
| Weekly close on Friday, server hour / minute | Check your broker |
| Alert minutes before the weekly close | 0 = off |
| Corner, X and Y offset, font size | Panel position |

## Limitations

- Server time updates with incoming ticks; on a closed market the clock stands at the last tick.
- Some firms reset the day at a time other than server midnight. The panel shows the clock; the rule is in your firm's terms.

## License

MIT. See [LICENSE](LICENSE).

## More free MT5 tools

- [MT5 Daily Loss Lock (Lite)](https://github.com/spectarfx/mt5-daily-loss-lock-lite) - locks the trading day at your daily loss limit
- [MT5 Daily Loss Planner](https://github.com/spectarfx/mt5-daily-loss-planner) - breach level and room left today
- [MT5 Prop Challenge Dashboard](https://github.com/spectarfx/mt5-prop-challenge-dashboard) - daily loss, floor, target and trading days in one panel
- [MT5 Gold Lot Size From Stop](https://github.com/spectarfx/mt5-gold-lot-size-from-stop) - lot size from your cash risk and stop distance
- [MT5 Server Day Clock](https://github.com/spectarfx/mt5-server-day-clock) - server time, offset and countdown to the next server day

Free web calculators and guides: https://spectarfx.com/gh

Trading involves high risk of loss. These are tools, not signals or advice.
