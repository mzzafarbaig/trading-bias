# trading-bias
## Daily market bias for the ZB trading bot

`bias.json` is updated automatically each weekday (about 9:55 AM, 7:55 PM and 10:55 PM Pakistan time) by a Claude scheduled task.
The MetaTrader 5 bot (ZB_SessionBreakout_EA_v2) reads it from:

https://raw.githubusercontent.com/mzzafarbaig/trading-bias/main/bias.json

Fields: `valid_until_unix` (bot ignores the file after this time), `risk_level` (0 normal, 1 half size, 2 no new trades), and per market `dir` (1 buy, -1 sell, 0 neutral) and `conf` (0-100).
