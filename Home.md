### Welcome to the Stock-Trading-Bot wiki!

# What is the Stock Bot?
The bots purpose is to earn money automatically through stocks, with little to no input from the user. 
## How does it work?
There are  main steps the bot during the process trading.

1. **Finding stocks in a channel pattern** (scraped off finviz stock screener using un-official [finviz API](https://github.com/mariostoev/finviz))
2. **Cycling through each stock and finding support and resistance**
3. **Combining support and resistance and potential profit to calculate rating of stock** (positive-rating: buy; negative-rating: short-sell; rating variable type: numpy64)
4. **Sorting stocks in a ranked list** (sorted by absolute value of rating)


