# TradingView Pine scripts for NQ / MNQ

Seven free indicators for TradingView, built around ICT ideas. They mark the chart for study. They are **not trade signals and not financial advice**.

## How to use one
1. Click the script, then the copy button.
2. In TradingView, open the Pine Editor and paste it in.
3. Click **Add to chart**.

## Guides: what to turn on and off
Each script has its own short guide. Click to read it here.
- [Time-Based Range](<How to use - Time-Based Range.md>)
- [Valid BOS + Sweep + IFVG](<How to use - Valid BOS + Sweep + IFVG.md>)
- [Q1-Q4 + Macro](<How to use - Q1-Q4 + Macro.md>)
- [First Presented FVG](<How to use - First Presented FVG.md>)
- [ICT SMT Divergence](<How to use - ICT SMT Divergence.md>)
- [Unicorn + Breaker to Breaker](<How to use - Unicorn + Breaker to Breaker.md>)
- [MMXM Specialist Open Measurement](<How to use - MMXM Specialist Open Measurement.md>)

## The scripts

### Hourly Quarters - Q1-Q4 + Macro Hourly
Marks the open of each hour and each 15-minute quarter, the first fair value gap of the hour, and the hourly macro window (:50 to :10). Use the **Show** setting to switch between quarters, macros or both. Chart timeframe: 15 minutes or lower.

### First Presented FVG - 4 Windows
Marks the first fair value gap that forms in each of four New York time windows: 7:01-7:29 PM, 12:01-12:29 AM, 9:31-9:59 AM and 1:31-1:59 PM. Use it on a 1-minute chart. It is not made for seconds charts.

### Valid BOS + Liquidity Sweeps SFP + Inverse FVG (Combined)
Breaks of structure, valid pullbacks and protective levels, liquidity sweeps with volume, inverse fair value gaps, the Unicorn pattern, and a breaker to breaker setup, in one indicator.

### Time-Based Range - 3 Entry Models + SD
Marks the high and low of three one-hour windows (1:12-2:12 AM, 8:12-9:12 AM and 6:12-7:12 PM New York), then one measurement from the range at a time, three entry models, and the CISD3candles pattern. Made for a 5-minute chart.

### ICT SMT Divergence (NQ vs ES)
Marks where only one of NQ and ES takes the previous high or low, by swings and by 90-minute and 22.5-minute cycles. Use it on a chart of 5 minutes or lower.

### Unicorn + Breaker to Breaker
Marks the Unicorn (a breaker block with a fair value gap over it) and the breaker to breaker setup (entry on one breaker, target inside the other). Made for a 1-minute chart.

### MMXM Specialist Open Measurement
Measures how far price runs up and down from the 18:00 and 00:00 New York opens, compares it with the 5-day average range, and shows it in a table. Use it on a chart of 1 hour or lower. The no return lines are for NQ and MNQ only.

## Credits and licenses
The time-based ranges and the three entry models in the Time-Based Range script come from **Rauf**. Thank you, Rauf.

The concepts in the MMXM Specialist Open Measurement script come from **ICT** (The Inner Circle Trader): 2016-17 Mentorship, Month 8, Lessons 1, 2, 3 and 8, and 2024 Mentorship, Lectures 3 and 5. The guide shows which part comes from which lecture.

The BOS / MSS detection in the Unicorn + Breaker to Breaker script is **Lenny_Kiruthu**'s, under the same Mozilla Public License 2.0 linked below.

The combined script includes other people's work, changed to fit:
- **Lenny_Kiruthu**, "Multi Timeframe Break of Structure(BOS) & Market Structure Shift(MSS)", [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/)
- **LuxAlgo**, Liquidity Sweeps and Inverse FVG portion, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Because of the LuxAlgo license, the combined script is **not for sale or commercial use**. If you share or change it, keep the credits and the same license.

Trading futures can lose more than you put in. Test everything yourself first.
