# How to use: Valid BOS + Liquidity Sweeps SFP + Inverse FVG (Combined)

For study only. It is not a trade signal and not financial advice.

## Best way to run it
By default the script only marks fair value gaps (FVG and IFVG) during the macro times. It works best with that turned **off**, so it shows any gap, and with the amount set low so the chart stays clean.

1. Open the settings (the gear next to the script name).
2. Scroll to **ICT Macro Settings**.
3. Untick **MACRO ONLY: mark FVG / IFVG only inside the macro windows below**.
4. Scroll up to **Inverse Fair Value Gaps**.
5. Keep **Show Original FVGs** ticked.
6. Set **Show Last N FVGs Only** to **1** or **2**.
7. Optional: **Max IFVGs to Display** is a separate number for the inverted gaps. Set it to 1 or 2 as well if you still see too many.
8. Press **OK**.

The hour from 6:00 to 7:00 PM New York still shows no gaps. To see them there too, untick **Keep the 18:00-19:00 marking hour dark** in ICT Macro Settings.

## Do not want to see the entries?
There are four entry models. You can turn off any of them.

| Entry model | Section in the settings | Untick |
|---|---|---|
| Sweep, then inverse FVG | **11 - Sweep -> IFVG model** | **Show the model** |
| Valid pullback, then the first FVG | **12 - Entry model 3** | **Run this entry model** |
| Unicorn (breaker + FVG) | **13 - Unicorn** | **Run the Unicorn block** |
| Breaker to breaker | **14 - Breaker to breaker** | **Run the breaker to breaker block** |

If you turn off the second one, also untick **Show the results table** in section **12e**.

With all of them off you still get the structure, the sweeps and the gaps.

## What it shows
- **BOS and MSS lines:** where structure broke or shifted.
- **VALID PULLBACK:** price came back and retested the level that broke.
- **PROTECTIVE:** the high or low that has to hold.
- **Liquidity sweeps:** a high or low that got taken, with how heavy the volume was. **SFP VOL** marks the ones that pass the volume and quality checks.
- **FVG and IFVG:** fair value gaps, and gaps that price closed through.
- **Unicorn:** a breaker block marked 1 and a fair value gap marked 2 in the same place.
- **Breaker to breaker:** price returns into one breaker and the target is inside the opposite one.

## Breaker to breaker (section 14)
**Short:** a low is purged and price breaks up (+Breaker). Later a high is purged into a higher timeframe fair value gap and price breaks down (-Breaker).
- **Entry:** price comes back into the -Breaker, which must be above EQ.
- **Stop:** the high of the -Breaker.
- **Target:** the middle of the +Breaker, which must be below EQ.

**Long** is the same thing upside down.

**A+** means the high or low reached a fair value gap on a timeframe you ticked: Daily, 6H, 4H, 1H or 15m. All five start on. Untick the ones you do not want. With all five on, almost every setup gets the A+ tag, so tick fewer to be more selective.

This part is new and has had very little testing. Study it before you rely on it.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. It is a long script, so give it a few seconds to load.

## Other things you can turn on or off
| Setting | What it does |
|---|---|
| Section 1: **Show** | Structure lines from your chart's timeframe |
| Section 2: **Show** | Structure lines from the 5-minute. Untick for a cleaner chart |
| Section 3: **Show** | Structure lines from the 15-minute. Off to start |
| Section 4: **Tag a break that had NO valid pullback** | Untick to remove those texts |
| Section 0 | How many old lines and texts stay on the chart |
| **Print relative volume on EVERY sweep** | Untick to only see volume on the tagged ones |
| **Use Trend Filter** | On = inverse gaps are checked against the 200 EMA. Off = no trend check |
| **Only tag SFP inside a trading window** | On = SFP tags only in the session windows you tick |
| **Show status table** | The table in the corner |

## Alerts
Make a TradingView alert, pick this script, then pick the one you want from the list.

## Credits and license
- **Lenny_Kiruthu:** the BOS / MSS detection, [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/)
- **LuxAlgo:** the Liquidity Sweeps and Inverse FVG part, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Because of the LuxAlgo license this script is **not for sale or commercial use**. Keep the credits if you share or change it.
