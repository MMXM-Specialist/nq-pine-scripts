# How to use: Time-Based Range - 3 Entry Models + SD

**Thank you to Rauf.** The time-based ranges and the three entry models come from his strategy.

For study only. It is not a trade signal and not financial advice.

## What it shows
- The high and low of three one-hour windows, New York time: **London 1:12-2:12 AM**, **New York 8:12-9:12 AM**, **Asia 6:12-7:12 PM**.
- The middle (50%) and the quarters (25% and 75%) of each range.
- One measurement at a time out of the range: SD 1-2-3, SD 0.5 steps, or the algorithmic level.
- Three entry models that wait for one side of the range to be taken first.
- CISD3candles: three candles in a row outside the range, and when price trades back through them.

Nothing is final until the window closes. After that the levels do not change.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. Use a **5-minute** chart to start. That is what it was tested on, with NQ.

## Set it up first
Open the settings (the gear next to the script name).

1. **Group 1, ranges:** untick the sessions you do not trade.
2. **Group 1, MAX RANGES TO SHOW:** 1 = only the latest range. Raise it to look back. It counts for each session. With all three sessions on, stay near 6.
3. **Group 2, MEASURE FROM:** pick **Wick** or **Body**.
4. **Group 2, SHOW:** pick one measurement.

| SHOW | What you get | Wick or body? |
|---|---|---|
| SD 1 - 2 - 3 | 1, 2 and 3 times the size of the range, above and below | Follows MEASURE FROM |
| SD 0.5 steps | Levels every half step, from 0.5 to 2.5 | Follows MEASURE FROM |
| Algorithmic level | The next price ending in 0 or 5 past the high and low, then 10, 20 and 30 points more | Always wick to wick |

## The 10-50% projections (group 2B)
They only work with **SD 1 - 2 - 3**.
- **On** when price is leaving the range.
- **Off** when price turns and comes back to the range. Only the SD lines stay.
- It waits for the candle to close before it turns off.

To hide them, untick **Draw zone projections**.

## The three entry models (group 3)
All three wait for the high or low of the range to be taken.
- **Model 1:** price closes through a fair value gap that was pointing the other way (inversion).
- **Model 2:** price closes past an order block made right at the high or low of the range.
- **Model 3:** price closes past three candles in a row going the other way. It is the backup, and only shows if Models 1 and 2 did not.

Do not want to see them? Untick **Model 1**, **Model 2** and **Model 3**.

## CISD3candles (group 9)
A three-candle pattern that only counts **outside** the range.
- **Buy zone:** anything under the range. It looks for the last **three down candles** in a row.
- **Sell zone:** anything above the range. It looks for the last **three up candles** in a row.
- The line goes on the **open of the first** of the three.
- **PCISD3candles** (P = potential): the pattern is set, but price has not traded through the line yet.
- **CISD3candles:** price traded through the line. A wick is enough.
- If the run keeps going to four, five or more candles, the line **moves to the newest three**. A wick through the line does not count until the run ends.
- After price turns, the P comes off if a later candle the same way trades past the low of the three (past the high for a sell).
- It uses the latest range that finished that trading day (6 PM to 6 PM New York). Before a range has finished, it marks nothing.

It was built on the **1-minute** chart. To hide it, untick **Mark CISD3candles**. To see more or fewer, change **Max marks to show, each side**.

## Stop the order block and iFVG boxes from stretching across the chart
When you first add the script, these boxes run all the way to the right edge. To make them **stop at the current candle and move with price**:

1. Open the settings (the gear next to the script name).
2. Go to group **6 - Entry zone boxes**.
3. Change **Extend** from **Right** to **None**.

That one setting covers all the entry boxes: the iFVG, the order block ("OB in liquidity") and the 3 candle rotation. To keep it that way every time you add the script, press **Defaults** at the bottom of the settings window and choose **Save as default**.

## What to turn off for a cleaner chart
| To hide | Untick |
|---|---|
| The 25% and 75% lines | Group 1: **Draw Q1 25% and Q3 75%** |
| The body lines | Group 1: **Draw body high / body low** |
| The shaded box | Group 1: **Draw the shaded range box over the window** |
| All SD or algorithmic lines | Group 2: **Draw the measurement picked below** |
| The table in the corner | Group 7: **Panel** (on / position) |

## Alerts
Leave **Fire alert() events** on in group 7. Then make a TradingView alert on this script and pick **Any alert() function call**.

## Good to know
- On Body, the box is drawn from the candle bodies but the algorithmic level still comes from the wicks. They will not line up. That is normal.
- TradingView allows 500 lines per script. With too many ranges showing, the oldest ones drop off.
