# How to use: Hourly Quarters - Q1-Q4 + Macro Hourly

For study only. It is not a trade signal and not financial advice.

## What it shows
- The open of every hour.
- The four 15-minute quarters of the hour: Q1 at :00, Q2 at :15, Q3 at :30, Q4 at :45.
- The first fair value gap that forms in each hour.
- The hourly macro, from :50 to :10.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. Use a chart of **15 minutes or lower**.

## The main switch
Open the settings (the gear next to the script name). At the top, under **View**, there is **Show**:

| Show | What you get |
|---|---|
| Hourly quarters | Hour opens, quarters and the first gap of the hour. This is how it starts |
| Macro hourly | Only the macro |
| Both | Everything |

If you do not see the macro, this is why. Change it to **Macro hourly** or **Both**.

## What to turn on or off
| Setting | What it does |
|---|---|
| **Show hour open :00** | The line at the open of each hour |
| **Q1, Q2, Q3, Q4** (Quarter opens) | The line at each quarter's open. Only Q2 is on to start |
| **Tag each 15m as Q1-Q4** | The Q1-Q4 text. Untick for a cleaner chart |
| **Divider at each hour** / **Divider at each quarter** | The up and down lines |
| **Hours kept on chart** | How many past hours stay. Lower it for a cleaner chart |
| **One first-presented FVG per hour** | The first gap of each hour |

## Macro settings (at the bottom)
| Setting | What it does |
|---|---|
| **Max macros to show** | How many macros stay on the chart. Starts at 3 |
| **Show the lines at :50 and :10** | The start and end of each macro |
| **Last inefficiency before a macro** | The last gap before it starts |
| **1st inefficiency within a macro** | The first gap inside it |
| **1st inefficiency after a macro** | The first gap once it ends |

## Alerts
Make a TradingView alert, pick this script, then pick one: hour open, any quarter open, the first gap of the hour, macro opens or macro closes.
