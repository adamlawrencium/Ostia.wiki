## Overview

**(1) DataHub**: Basically all the data from the exchange servers can be fed into something called a DataHub - where we store all relevant information any strategy would need about currency pairs. Indicators can either be stored here, or calculated upon a strategy's request (might affect efficiency).

**(2) Strategies**: The data from DataHub can be called by any strategy. Originally I was thinking about using Websockets to emit all the data, then have the strategies open up listeners based on what data they want. @BirchellE helped me realize that we can just call the all exchange objects since Node keeps everything live and updated. 

**(3) TradingHub**: The strategies then send all their orders to our TradingHub, which contains exchange API wrappers/interfaces. The TradingHub then sends those requests out to the relevant exchanges.

**Possible issues:**
- Standardizing exchange data to a universal format that can be used by any strategy.
- Inefficiencies calculating trading indicators that aren't being used (might be fixable by having strategies calculate them instead).
- Redundancies involved with creating API wrappers in TradingHub, when API framework might already be available in DataHub.

Overall, I think this architecture provides clean boundaries between our distinct components (modularity), and will allow us to add a backtesting feature or plug-in any exchange or strategy (extensibility) we or a user might need.

![ostia archit-2](https://cloud.githubusercontent.com/assets/10917080/19633785/257c62b0-9983-11e6-9f58-b5b841b7df94.png)
