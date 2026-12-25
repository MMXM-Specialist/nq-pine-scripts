# TradingView Pine scripts for NQ / MNQ

Three free indicators for TradingView, built around ICT ideas. They mark the chart for study. They are **not trade signals and not financial advice**.

## How to use one
1. Click the script, then the copy button.
2. In TradingView, open the Pine Editor and paste it in.
3. Click **Add to chart**.

## The scripts

### Hourly Quarters - Q1-Q4 + Macro Hourly
Marks the open of each hour and each 15-minute quarter, the first fair value gap of the hour, and the hourly macro window (:50 to :10). Use the **Show** setting to switch between quarters, macros or both. Chart timeframe: 15 minutes or lower.

### First Presented FVG - 4 Windows
Marks the first fair value gap that forms in each of four New York time windows: 7:01-7:29 PM, 12:01-12:29 AM, 9:31-9:59 AM and 1:31-1:59 PM. Use it on a 1-minute chart. It is not made for seconds charts.

### Valid BOS + Liquidity Sweeps SFP + Inverse FVG (Combined)
Breaks of structure, valid pullbacks and protective levels, liquidity sweeps with volume, inverse fair value gaps, and the Unicorn pattern, in one indicator.

## Credits and licenses
The combined script includes other people's work, changed to fit:
- **Lenny_Kiruthu**, "Multi Timeframe Break of Structure(BOS) & Market Structure Shift(MSS)", [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/)
- **LuxAlgo**, Liquidity Sweeps and Inverse FVG portion, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Because of the LuxAlgo license, the combined script is **not for sale or commercial use**. If you share or change it, keep the credits and the same license.

Trading futures can lose more than you put in. Test everything yourself first.
