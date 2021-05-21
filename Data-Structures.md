# Info On Datastructures

## Stock List (Stocks):
List of stocks calculated by the stockCalc() function.
### Individual stock info structure (indexing):
Each stock is a nested list; each index represents a different aspect of the stock:
* [0] Ticker (str)
* [1] Rating (numpy64)
* [2] Current Price (float, 2 digits)
* [3] Amount of shares that should be bought/sold (int)
* Stock Ex: ['EARS', 48.380305981657315, 3.33, 373879]