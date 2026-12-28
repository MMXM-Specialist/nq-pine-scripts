# How to use: Unicorn + Breaker to Breaker

For study only. It is not a trade signal and not financial advice.

## What it shows
**Unicorn.** Four swing points and two boxes.
- Buy: **Low**, **High**, **Lower low**, then price closes above the High (**Higher high**).
- Sell: the same thing upside down.
- Box **1** is the breaker block. Box **2** is the fair value gap over it. Nothing is drawn unless both are there and they overlap.
- **UNICORN BUY / UNICORN SELL** prints when price first comes back into the overlap.

**Breaker to breaker.** Entry on one breaker, target inside the opposite one.
- It draws the entry breaker, the target breaker, the EQ line (the middle of the move) and a stop line.
- **BREAKER ENTRY** prints when price comes back into the entry breaker.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. It was built and used on the **1-minute** chart with NQ / MNQ.

## Set it up first
| You want to | Setting |
|---|---|
| Turn the Unicorn off | **Run the Unicorn block** |
| Turn breaker to breaker off | **Run the breaker to breaker block** |
| See the BOS / MSS lines too | **Show the BOS / MSS lines and texts on the chart** (off to start; the script still reads them) |
| Show more or fewer | **Unicorns to show** and **Setups to show** |

## It is not marking a pattern I can see
Check the **swing length**. A swing high only counts if it is the highest of that many candles on each side. One slightly higher candle nearby is enough to cancel it.
- Unicorn: **Swing length, bars each side**. Starts at 6.
- Breaker to breaker: **Swing length** in the BOS / MSS group. Starts at 6.

A lower number catches smaller swings, a higher number only the bigger ones. Changing it changes which setups you get, so some that showed before may be gone.

## Breaker to breaker shows up a lot less
That is normal. It needs all of these at once:
1. Two breakers, one bullish and one bearish.
2. One above EQ and one below it.
3. No new high or low outside the move.
4. The turning point reached a Daily, 6H, 4H, 1H or 15m fair value gap.

For number 4, tick only the timeframes you want. Or untick **Only show a setup when its high / low reached a fair value gap ticked below** to skip it.

## Alerts
Make a TradingView alert on this script and pick the one you want, or pick **Any alert() function call** for all of them.

## Credit
The BOS / MSS detection is from **Lenny_Kiruthu**, [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/), changed to fit.
