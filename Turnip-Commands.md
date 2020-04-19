# Turnip Commands

These are the commands to do with turnip price predictions.

## Add Price: `<ap`
This command allows you to add the price the Nooklings give you
to the turnip price predictor for today.

Syntax `<ap time bells`
- `time`: The time it the price you got was for. Either **AM** or **PM**
- `bells`: The price your turnips will sell for.

## Add Buy Price: `<setBuyPrice`
This allows you to set the price of the price you bought your turnips for
from Daisy Mae.

Syntax `<setBuyPrice bells`
- `bells`: The price you bought your turnips for from Daisy Mae on **Your** island

## Turnip Summary `<ts`
This allows you the see the turnip summary for the current week from the bot.

Syntax `<ts`

Expected output
```
    Time            Price €[Low:High]       Likely €[Low:High]      Odds% 
    Monday_AM:      81                      81                      100.00%
    Monday_PM:      77                      77                      100.00%
    Tuesday_AM:     72                      72                      100.00%
    Tuesday_PM:     68                      68                      100.00%
    Wednesday_AM:   115                     115                     100.00%
    Wednesday_PM:   106                     106                     100.00%
    Thursday_AM:    140                     140                     100.00%
    Thursday_PM:    147                     147                     100.00%
    Friday_AM:      [125, 146]              [139, 146]              54.66%
    Friday_PM:      [36, 90]                [40, 81]                86.52%
    Saturday_AM:    [32, 87]                [35, 79]                89.03%
    Saturday_PM:    [28, 84]                [31, 76]                88.15%
```

If you don't see anything, you may have given the bot invalid data through the week.

## Add Specific Turnip Price `<addTurnipPrice`
Allows you to add the turnip sale price to the Nooklings
on a specific day and time.

syntax `<addTurnipPrice date time bells`
- `date`: The date to add for
- `time`: The time it the price you got was for. Either **AM** or **PM**
- `bells`: The price your turnips will sell for.