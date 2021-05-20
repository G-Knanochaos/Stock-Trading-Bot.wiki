# What is the Stock Bot?
The bot's purpose is to earn money automatically through stocks, with little to no input from the user. 
## How does it work?
There are main steps the bot uses during the process of trading. These are the steps:

1. **Finding stocks in a channel pattern** (scraped off finviz stock screener using [un-official finviz API](https://github.com/mariostoev/finviz))
2. **Cycling through each stock and calculating support and resistance** (calculated using a heavily modified version of [gianlucamalato's support and resistance detector](https://github.com/gianlucamalato/machinelearning/blob/master/Support_and_resistance.ipynb))
3. **Combining support and resistance and potential profit to calculate the rating of each stock** (positive-rating: buy; negative-rating: short-sell; rating variable type: numpy64)
4. **Sorting stocks in a ranked list** (sorted by absolute value of ratings)
5. **Storing ranked list in a JSON file for future reference**


