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

![A image with the output of the <ts command. If you're using a screen reader, take a look at using <tst that's made to have better screen reader support](https://images-ext-1.discordapp.net/external/Je696dpTwb5QPrvwJ9xqFh-mvSvKWfhYanpDz5hsa2k/https/vleedn.fra1.cdn.digitaloceanspaces.com/TurnipBot/predictions/113026708071821312-2020-04-20-19-01-12.png?width=388&height=905)

If you don't see anything, you may have given the bot invalid data through the week.

## Turnip Summary `<tsgraph`
This allows you the see the turnip summary for the current week as a 2 part graph.

* Purple is the total price range
* Green in the expected price range
* These can overlap if they are the same.
* The right-hand side is the chance prediction for the expected price range.

Syntax `<tsgraph` or `<tsg`

Expected output

![Graphed turnip summary](https://images-ext-1.discordapp.net/external/omWKaqV4y0SWbVpZCTa3PdLEPtis8eFni4DdSlzIYHw/https/vleedn.fra1.cdn.digitaloceanspaces.com/TurnipBot/predictions/Graph113026708071821312-2020-04-21-16-08-29.png)

If you don't see anything, you may have given the bot invalid data through the week.

## Turnip Summary as Text `<tst`
This allows you the see the turnip summary for the current week from the bot as a text code block in Discord.
This is made more for screen reader users.

Syntax `<tst`

Expected output

```
    Time            Price(Bells)  Likely(bells) Odds(%)
    Monday_AM       36 - 154      66 - 72       11.55%
    Monday_PM       66            66            100.00%
    Tuesday_AM      55 - 154      61 - 62       8.31% 
    Tuesday_PM      44 - 154      99 - 126      49.09%
    Wednesday_AM    45 - 219      125 - 126     3.44% 
    Wednesday_PM    36 - 220      126           1.48% 
    Thursday_AM     36 - 220      126           1.32% 
    Thursday_PM     36 - 220      126           1.29% 
    Friday_AM       32 - 220      126           1.21% 
    Friday_PM       28 - 220      126           1.14% 
    Saturday_AM     23 - 220      99 - 126      2.46% 
    Saturday_PM     19 - 219      99            1.40% 
```

If you don't see anything, you may have given the bot invalid data through the week.

## Add Specific Turnip Price `<addTurnipPrice`
Allows you to add the turnip sale price to the Nooklings
on a specific day and time.

syntax `<addTurnipPrice date time bells`
- `date`: The date to add for in the following format `DD/MM/YYYY`
- `time`: The time it the price you got was for. Either **AM** or **PM**
- `bells`: The price your turnips will sell for.

## Remove Invalid Data  `<rid`
This command allows you to ask the bot to remove data in your turnip price tacker
that might be causing an issue with getting a Turnip Summary.

It works backwards from the last day you gave it and then deletes the price data we have on file
until we can generate a valid summary.

syntax `<rid`