
## Class Portfolio

| def & atr | doc str|
|----------|--------|
|  __init__(self) |self.equity = 0|
|  orders | returns a list of all open orders with all defult args |
|  position | create a list of all owned position |
|  owned_stock_qty(self, stock) | returns quantity of owned of a stock Stock (obj) |
|  owned_stocks | returns a list of owned stocks |
|  sell_list(self, lst) | takes a list of Stocks and sells all stocks in that list |
|  __repr__(self) | returns equity |
|  __str__(self) | returns position |

## Class Exchange

| def & atr | doc str|
|----------|--------|
| __init__() |self.name = ""|
| is_open | returns if the exchange is open |
| assets_raw | returns a list of all available stocks in exchanges list |
| symbols | returns a list of all symbols |
| stocks | returns a list of objects Stocks |

## Class Stock 

| def & atr | doc str|
|----------|--------|
|     __init__(self, symbol) | make object |
|     price | returns the current price of given symbol (str) |
|     value| takes a string sym. Gets and returns the stock value at close |
|     buy(self, qty int) | buys a stock. Takes int qty and a string sym |
|     sell(self, qty int) | sells a stock. Takes int qty and a string sym|
|     order(self, qty int, beh str) | submit order and is a template for order |
|     is_shortable | checks if stock can be shorted |
|     can_borrow |check whether the name is currently|
|     barset(self, limit int) | returns barset for stock for time period lim |
|     historical_data(self, nr_days=1000) |returns a list of the stocks closing value,|
|     week_pl_change | Percentage change over a week |
|     is_tradable | return if the stock can be traded|
|     position | returns position of stock |
|     today_plpc | stock today's profit/loss percent |
|     plpc | stock sym (str) Unrealized profit/loss percentage |
|     exchange_is_open | returns if exchange is open |
|     __repr__(self) |returns symbol@price |
|     __str__(self) |returns symbol|
|     __eq__(self, other) | stock.price == other_stock.price |
|     __ne__(self, other) | stock.price != other_stock.price |
|     __lt__(self, other) | stock.price < other_stock.price |
|     __le__(self, other) | stock.price <= other_stock.price |
|     __gt__(self, other) | stock.price > other_stock.price |
|     __ge__(self, other) | stock.price >= other_stock.price |
|     __add__(self, other) | stock.price + other_stock.price |
|     __sub__(self, other) | stock.price - other_stock.price |
|     __mul__(self, other) | stock.price * other_stock.price |
|     __truediv__(self, other) | stock.price / other_stock.price |
|     __floordiv__(self, other) | stock.price // other_stock.price |
|     __abs__(self) | abselute value of the price |
|     __int__(self) | int(self.price) |
|     __float__(self) | float(self.price) |
|     __round__(self, nDigits) | rounds self.price, with n number of digits |

## Alpaca

| def & atr | doc str|
|----------|--------|
| authentication_header() | get's key and returns the key in JSON format |
| api() | returns object for API |


## Config 

| def & atr | doc str|
|----------|--------|
| var IS_LOGGING | logging (bool) |
| var LOG_FILE | path for file to save (str) | 
| var DEBUG | debug flag (bool) | 


## Util 
| def & atr | doc str|
|----------|--------|
| reformat_position(position) | reformat position to be float values |
