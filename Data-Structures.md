# Info On Datastructures
The stocks are split into two lists after being analyzed. Most stocks are rejected and not listed. Stocks whose current price is within support and resistance are put into one list. Stocks among that list that pass the STCT test are put into another list of stocks that will actually be bought. 

### What is the STCT test?
The strength trend contradiction test is a test to see whether or not a stock has bounced off support or resistance. If it has bounced off, it will be bought. 

## Stock List 1 (FullStocks, stock.json):
List of stocks calculated by the stockCalc() function that did not pass the STCT test
### Individual stock info structure (indexing):
Each stock is a nested list; each index represents a different aspect of the stock:
* [0] Ticker (str)
* [1] Rating (numpy64)
* [2] Resistance (float)
* [3] Support (float)
* [4] Average Daily Volatility (float)
* [5] Trend (list, 2 floats)
* [6] Strength (float)
* [7] Average Low to Previous Close (float)
* [8] Average High to Previous Close (float)
* [9] Strength and Trend Contradiction Test (boolean)
* Stock Ex: {
        "Ticker": "XLG",
        "Rating": -27.03319190360316,
        "Resistance": 369.30307864102645,
        "Support": 331.2492792533681,
        "Average Daily Volatility": 0.7705678141150363,
        "Trend": [
            5.033046257942288,
            355.31
        ],
        "Strength": -5.37113917062535,
        "Average Low to Previous Close": -0.5028047646826882,
        "Average High to Previous Close": 0.6006537362095019,
        "Strength and Trend Contradiction Test": false,
        "Open Close Average": 0.6620997094506332
    }