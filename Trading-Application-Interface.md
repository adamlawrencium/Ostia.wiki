Now that we have a basic overview of architecture, we need to design how the strategies are actually to trade.

I propose each strategy takes in a config file:

``` javascript
config = {
  strategyName: "EMA",       // exponential moving average
  exchanges:    ["GDAX"],    // exchanges strategy will trade
  pair:         "BTC_ETC",   // or "none" for every pair
  capital:      3000,        // starting capital
  time_frame:   4,           // how long to trade
  blah:         "other param"
}
```

This creates standardization across all of our strategies and let's others design their own easily as well.
Next we need to initialize the live data sources for the strategy:

``` javascript
var exchange = config.exchanges[0];
var path = "./js/data-parsing/" + exchange + ".js";
var exchange = require(path)(allExchangeData.exchange)

var TradingHub = new TradingHub(config.exchanges[0]);
var DataHub = TradingHub.createOrderbooks();
var orderbook = DataHub.getOrderbooks();
```

These set up all the data the strategy will ever need to run.
Now that everything it set up, the strategy can run through the data and start its own trading logic . We can decide on a standard for trading logic organization, but for now:
[pseudocode]

``` javascript
function SimpleMovingAverage(orderbooks) {
  // find opportunity
  // import indicators like X-day average
  // create an order object
  var order = {
    pair:   config.pair
    buy:    true,
    sell:   false,
    amount: 100
  }
  return order;
}

// Main 
function main() {
  var start_time = getDate();
  while (start_time - getData() <  time_frame) {    // trade for specified time frame
    if (new_data == true) {
     var order = SimpleMovingAverage(orderbook);
      if (order.buy == true || order.sell == true) {    // see if there's actionable order
        TradingHub.trade(order);    // trade
      }
    }
  }
}
main();
exit(1);
```
