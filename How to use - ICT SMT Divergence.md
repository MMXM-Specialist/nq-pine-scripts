# How to use: ICT SMT Divergence (NQ vs ES)

For study only. It is not a trade signal and not financial advice.

## What it shows
NQ and ES normally move together. An SMT is when **only one of them** takes the previous high or low. If both take it, or neither does, nothing is marked.

- **Bearish SMT (↓):** at the highs. One made a higher high and the other did not.
- **Bullish SMT (↑):** at the lows. One made a lower low and the other did not.

It finds them two ways:

| Type | What it compares |
|---|---|
| Swing SMT | The last two swing highs or swing lows |
| Cycle SMT 90m | Each 90-minute block of time with the one before it |
| Cycle SMT 22.5m | Each 22.5-minute block of time with the one before it |
| SMT STACK | A 22.5m SMT that comes soon after a 90m SMT in the same direction |

SMT is for **confirmation**. Use it at a level you already care about, not by itself.

## Put it on your chart
1. Open the script file on GitHub and press the copy button.
2. In TradingView, open the **Pine Editor**, delete what is there, and paste.
3. Press **Save**, then **Add to chart**.
4. Open an NQ, MNQ, ES or MES chart, **5 minutes or lower**.

It picks the other market for you: ES on an NQ chart, NQ on an ES chart. The small table in the bottom right shows the pair. If it says **PAIR NOT LOADED** in red, the script cannot read the other market and will not mark anything.

## Set this first: when it looks for SMT
Open the settings (the gear next to the script name) and find **Only flag an SMT…**

| Choice | What you get |
|---|---|
| Kill zones only | London 2:00-5:00 AM, NY 7:00-10:00 AM, PM 1:30-4:00 PM. This is how it starts |
| Inside a session | Only the hours you type in **Session (New York)** |
| Everywhere | All day. Expect a lot more marks |

**Trade Asia?** The kill zones do not include it. Pick **Inside a session** and type your Asia hours, or pick **Everywhere**.

## What to turn on or off
| To do this | Setting |
|---|---|
| Hide the swing SMTs | Untick **Bullish SMT (at swing lows)** and **Bearish SMT (at swing highs)** |
| Hide all the cycle SMTs | Untick **Enable cycle SMT** |
| Hide only one cycle | Untick **90m — external cycle** or **22.5m — internal cycle** |
| Hide the text | Untick **Labels** (swing SMTs only) |
| Remove the color behind a stack | Untick **Tint the background on a stack** |

A stack needs both cycles on.

## For a cleaner chart
Lower how many old ones stay:
- **Historical swing SMTs to show** (starts at 6)
- **Historical 90m SMTs to show** (starts at 2)
- **Historical 22.5m SMTs to show** (starts at 3)
- **Historical stacked SMTs to show** (starts at 1)

To get fewer and bigger swings, raise **Swing length (bars each side)**.

## Alerts
Make a TradingView alert on this script and pick **Any alert() function call**. To be alerted on cycles only when both agree, tick **Only alert when BOTH agree (external + internal)**. Swing SMT alerts still come through.

## Good to know
- A swing SMT shows up **late on purpose**. The script waits 5 candles to be sure the swing is real.
- A cycle SMT shows **early**. Its line then follows price to the real high or low.
- If the other market takes its level too, the cycle SMT is **removed**. Many of them are, so wait for the high or low to be in. The alert still fires early.
- A swing SMT fades once a candle closes past the high or low it formed at.
- The script calls a stack "high probability". That only means both cycles agree. It is not a tested win rate.
