# Trader

## Definition
Trader is a concept that contains that defines the trading limitations, execution permissions, authorization flows and base currency so on for a single or a set of strategies that given trader will be trading with. 


## Trading Limitations
Trader contains a limitation policy that defines trading Limitation. Before each order is send out, all trading limitations will be checked and only if none is breached can the order be sent out. One example of limitation is, total exposure in $ term < $10,000,000. Before the order is send out, this condition will be checked. if your holding position plus your incomplete orders has a total exposure greater than $10,000,000, the order will not be sent out, and will be a failed order.

## Execution permissions
Trader can have a specific set of permissions, for example stock order can be sent out directly, but future or option order need manual authorization from human trader.

## Base currency
Base currency can be set so that profit and loss can be marked and calculated in base currency. 