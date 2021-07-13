# cira/
## cira/util.py
**def reformat_position(position)** \
`reformat position to be float values ` 


## cira/__init__.py

## cira/exchange.py
### class Exchange()
`This is the class instence of the Exchange.         ` \
`This class is used for interaction with the exchanges, ` \
`for exampel NYSE. The exchange returns data and list of Stocks. ` 

> **def \_\_init\_\_(self)** \
> `None` 
>
> **@property \
def is_open(self)** \
> `returns if exchange is open ` 
>
> **def assets_raw(self)** \
> `returns a list of all avilabel stocks in exchanges list ` 
>
> **@property \
def symbols(self)** \
> `returns a list of all symbols ` 
>
> **@property \
def stocks(self)** \
> `returns a list of objects Stocks ` 
>
> **@property \
def historical_data(self)** \
> `gathers all historical data on all stocks, {"sym":[data]} ` 
>

## cira/alpaca.py
**def authentication_header()** \
`get's key and returns key in json format ` 

**def api()** \
`returns object for api ` 


## cira/stock.py
### class Stock()
`This is the class instence of a Stock. ` \
`This class is for interaction of a Stock  ` 

> **def \_\_init\_\_(self, symbol: str)** \
> `None` 
>
> **@property \
def price(self) -> float** \
> `returns the current price of given symbol (str) ` 
>
> **@property \
def value(self) -> float** \
> `takes a string sym. Gets and returns the stock value at close ` 
>
> **def buy(self, qty: int)** \
> `buys a stock. Takes int qty and a string sym ` 
>
> **def sell(self, qty: int)** \
> `sells a stock. Takes int qty and a string sym` 
>
> **def order(self, qty: int, beh: str) -> float** \
> `submit order and is a template for order ` 
>
> **@property \
def is_shortable(self) -> bool** \
> `checks if stock can be shorted ` 
>
> **@property \
def can_borrow(self) -> bool** \
> `check whether the name is currently` \
`available to short at Alpaca` 
>
> **def barset(self, limit: int)** \
> `returns barset for stock for time period lim ` 
>
> **def historical_data(self, nr_days=1000)** \
> `returns a list of the stocks closing value,` \
`range of 1 to 1000 days` 
>
> **@property \
def week_pl_change(self)** \
> `Percentage change over a week ` 
>
> **@property \
def is_tradable(self)** \
> `return if the stock can be traded  ` 
>
> **@property \
def position(self)** \
> `returns position of stock ` 
>
> **@property \
def today_plpc(self)** \
> `stock today's profit/loss percent ` 
>
> **@property \
def plpc(self)** \
> `stock sym (str) Unrealized profit/loss percentage ` 
>
> **@property \
def exchange_is_open(self) -> bool** \
> `returns if exchange is open ` 
>
> **def \_\_repr\_\_(self)** \
> `None` 
>
> **def \_\_str\_\_(self)** \
> `None` 
>
> **def \_\_eq\_\_(self, other)** \
> `None` 
>
> **def \_\_ne\_\_(self, other)** \
> `None` 
>
> **def \_\_lt\_\_(self, other)** \
> `None` 
>
> **def \_\_le\_\_(self, other)** \
> `None` 
>
> **def \_\_gt\_\_(self, other)** \
> `None` 
>
> **def \_\_ge\_\_(self, other)** \
> `None` 
>
> **def \_\_add\_\_(self, other)** \
> `None` 
>
> **def \_\_radd\_\_(self, other)** \
> `None` 
>
> **def \_\_sub\_\_(self, other)** \
> `None` 
>
> **def \_\_rsub\_\_(self, other)** \
> `None` 
>
> **def \_\_mul\_\_(self, other)** \
> `None` 
>
> **def \_\_rmul\_\_(self, other)** \
> `None` 
>
> **def \_\_truediv\_\_(self, other)** \
> `None` 
>
> **def \_\_rdiv\_\_(self, other)** \
> `None` 
>
> **def \_\_floordiv\_\_(self, other)** \
> `None` 
>
> **def \_\_rfloordiv\_\_(self, other)** \
> `None` 
>
> **def \_\_abs\_\_(self)** \
> `None` 
>
> **def \_\_int\_\_(self)** \
> `None` 
>
> **def \_\_float\_\_(self)** \
> `None` 
>
> **def \_\_round\_\_(self, nDigits)** \
> `None` 
>

## cira/config.py

## cira/portfolio.py
### class Portfolio()
`The class Portfolio, is for ` \
`interacting with your own protfolio. ` 

> **def \_\_init\_\_(self)** \
> `None` 
>
> **@property \
def orders(self)** \
> `returns a list of all open orders with all diffult args ` 
>
> **@property \
def position(self)** \
> `create a list of all owned position ` 
>
> **def owned_stock_qty(self, stock)** \
> `returns quantity of owned of a stock Stock (obj) ` 
>
> **@property \
def owned_stocks(self)** \
> `returns a list of owned stocks ` 
>
> **def sell_list(self, lst)** \
> `takes a list of Stocks and sells all stocks in that list ` 
>
> **def \_\_repr\_\_(self)** \
> `None` 
>
> **def \_\_str\_\_(self)** \
> `None` 
>

## cira/logging.py
**def format_log_action(act: str, sym: str, qty: int)** \
`formats info for logging ` 

**def log(log_data)** \
`writes log data to file ` 
