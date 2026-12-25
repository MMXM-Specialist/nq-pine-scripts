# How to use: First Presented FVG - 4 Windows

For study only. It is not a trade signal and not financial advice.

## What it shows
The **first** fair value gap that forms in each of four windows, New York time:

| Window | Time |
|---|---|
| W1 | 7:01-7:29 PM |
| W2 | 12:01-12:29 AM |
| W3 | 9:31-9:59 AM |
| W4 | 1:31-1:59 PM |

It takes the first one, any size, up or down. Then that window is done. If no gap forms, nothing is drawn.

The boxes move forward with price until 6:00 PM. Then everything clears and a new day starts.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. Use a **1-minute** chart. Do not use a seconds chart.

## What to turn on or off
Open the settings (the gear next to the script name).

| Setting | What it does |
|---|---|
| **W1, W2, W3, W4** (group 1) | Untick the windows you do not trade |
| **Keep previous cycles' boxes** (group 1) | Off = only today. On = past days stay on the chart |
| **24-hour clock in labels** (group 1) | Untick if you do not want 24-hour time |
| **Detect gaps on** (group 1) | Leave it at 1. That is the standard for this gap |
| **Middle line (CE)** (groups 2 to 5) | The 50% line inside each box |
| **Background** (groups 2 to 5) | The color inside each box |
| **Show panel** (group 6) | The table in the corner |

Each window has its own colors and text in groups 2 to 5.

## Alerts
Leave **Alert when a window's gap is found** on in group 7. Then make a TradingView alert on this script and pick **Any alert() function call**.
