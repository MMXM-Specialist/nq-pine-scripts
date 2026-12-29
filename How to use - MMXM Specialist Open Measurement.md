# How to use: MMXM Specialist Open Measurement

For study only. It is not a trade signal and not financial advice. It gives no entry, stop or target.

## What it shows
It takes two opening prices, **18:00** and **00:00** New York, and measures how far price runs up and down from each one.

- **Open lines:** the 18:00 open and the 00:00 open.
- **No return lines:** one above and one below each open, 33% of the 5-day average daily range (ADR) away to start.
- **Table:** all the measurements, plus a call for each open.

Every line stops at **5:00 PM New York**, when the trading day ends.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. Use a chart of **1 hour or lower**. A candle has to open at exactly 18:00 and 00:00, or that open is not measured.

The no return lines only work on **NQ and MNQ**. The rest works on other markets.

## Reading the table
| Row | What it means |
|---|---|
| Up from open / Down from open | How far price has gone each way |
| Which came first | Whether the high or the low was made first |
| Smaller leg (Judas) | The shorter of the two moves, and how much of ADR it is |
| Range vs ADR | How much of a normal day's range is used |
| CALL | What the day looks like right now |
| Point of no return | Whether a no return line was hit, and which low or high to watch |
| WHAT TO LOOK FOR | The prices that would change the call |

## Reading the CALL
| Call | What it means |
|---|---|
| BULLISH PO3 | A small dip under the open, price is back above it, and the up move is bigger |
| BEARISH PO3 | A small rise over the open, price is back below it, and the down move is bigger |
| MIXED | Both moves are too big. Not a clean power of three |
| WAITING | Nothing clean yet |

The call follows price, so it **can change** until the measurement ends.

## The "holds" number
Example: **LOW holds 57%** on the upper 18:00 line. When price reached that line in the past, the low already made stayed unbroken until the measurement ended 57% of the time.

- Counted on NQ, January 2010 to June 2026.
- **It is not an edge.** It is a measurement, not a reason to enter.
- It counts from the moment the line is hit. It does not update as the day goes on.
- **HIT, LOW broke** (or HIGH broke) means it did not hold this time.

## What to turn on or off
| You want to | Setting |
|---|---|
| Hide an open line | **Show line** in that line's group |
| Hide the no return lines | **Show lines** in the 18:00 or 00:00 group |
| Move the no return lines | **Distance from the open, % of ADR** |
| Hide the holds number on the lines | **Show the hold number on the line** |
| Hide the table | **Show table** |
| Move the table | **Position** |

## Good to know
- **Only the lines stop at 5:00 PM.** The 00:00 numbers keep counting until midnight, so the text on a stopped line can still change to HIT.
- To end the 00:00 count with the day, set **Window ends** to **Futures day roll (18:00)**. The holds numbers were counted on full 24-hour windows, so they will not fit as well.
- When each measurement ends, one line is saved in the **Pine logs**. You can turn that off in the settings.
- This script has no alerts.

## Credit: ICT, and the lectures it comes from
The concepts are from **ICT**, The Inner Circle Trader (Michael J. Huddleston).

| In the script | Where ICT teaches it |
|---|---|
| Power of three, and the opening price as the key | 2016-17 Mentorship, Month 8 (April 2017), Lesson 8: Integrating Day Trades with HTF Entries |
| The 00:00 (midnight) open | Month 8, Lesson 8, and Lesson 2: Defining the Daily Range |
| The 18:00 (6:00 PM) open as the start of the new trading day | 2024 Mentorship, Lectures 3 and 5 |
| The smaller leg (Judas) at about 1/3 of ADR | Month 8, Lesson 3: Central Bank Dealers Range |
| The wrong-way limit | Month 8, Lesson 8 |
| 5-day ADR as the expected range | Month 8, Lesson 1: Essentials to ICT Day Trading |

**Not from a lecture:** the holds numbers, the no return lines, and turning ICT's pip numbers into a percent of ADR.
