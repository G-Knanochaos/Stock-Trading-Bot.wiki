# Info On Datastructures

## Stock List (Stocks):
List of stocks calculated by the stockCalc() function.
### Individual stock info structure (indexing):
Each stock is a nested list; each index represents a different aspect of the stock:
* [0] Ticker (str)
* [1] Rating (numpy64)
* [2] Resistance (float, 2 digits)
* [3] Support (float, 2 digits)
* [4] Current Price (float, 2 digits)
* [5] Amount of shares that should be bought/sold (int)
* [6] Total amount spend on stock (float, 2 digits)
* Stock Ex: {"Ticker": "EARS", "Rating": -74.51626864683989, "Resistance": 5.45, "Support": 3.159, "Price": 3.54, "Shares": -14636, "Total Spent": -51809.18}