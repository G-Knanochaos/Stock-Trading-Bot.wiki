# What is the Stock Bot?
The bot's purpose is to earn money automatically through stocks, with little to no input from the user. 
## How does it work?
There are main steps the bot uses during the process of trading:
### 1. Finding stocks in a channel pattern 
* Stocks in a channel pattern are all scraped from the finviz stock screener. 
* Stocks are scraped off finviz stock screener using [un-official finviz API](https://github.com/mariostoev/finviz)
* The tickers of the top stocks in each pattern are returned and filed into a list (Stocks)

***

### 2. Cycling through each stock and calculating support and resistance 
* The program cycles through the stocks and determines support and resistance
* Calculated using a heavily modified version of [gianlucamalato's support and resistance detector](https://github.com/gianlucamalato/machinelearning/blob/master/Support_and_resistance.ipynb)
* It calculates a rating for the stock using this algorithm
> rating = (rDis+sDis) * 100
* rDis is the distance from the current price to the resistance level **(percent, negative)**. sDis is the distance from the current price to the support level **(percent, positive)**. The potential profit is also fed into the algorithm indirectly through the calculation of rDis and sDis
* It is specifically designed so that the farther the current price is from the center of the channel, the greater the rating exponentially. 

***

6.
4. **Sorting stocks in a ranked list** (sorted by absolute value of ratings)
5. **Storing ranked list in a JSON file for future reference**


