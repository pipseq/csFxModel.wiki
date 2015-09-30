# PipSeq fxCoreLink Design

## Integration Architecture

![Integration Architecture diagram](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Doc/Integration%20Architecture.jpg)


#### Eventing


#### Use of single-threaded queuing


### Table management


### Expert interface


## Assumptions

From ForexConnect API SDK.NET (ForexConnectAPINET.chm)
class O2GTableManager  

> Advantages of the O2GTableManager usage

> The following list summarizes the advantages that the O2GTableManager usage provides:

> In-memory representation of the trading tables with up-to-date values by the descendants of the O2GTable class.

> Access to the calculated fields (i.e. PipCost in the Offers table is accessible through the use of the PipCost method, UsableMargin in the Accounts table is accessible through the use of the UsableMargin method, etc.). All calculated fields are updated automatically.

> Access to the Summary table information through the use of the methods of the O2GSummaryTableRow class.

> Separate subscriptions to trading table events. The events are described in the IO2GTableListener interface documentation.

> Note: The disadvantage of the table manager usage is the decrease in performance. The performance decreases because the values of the calculated fields are computed with every price change. If your application does not need the values of the calculated fields, the table manager usage is not recommended.

Design note: Given the need to satisfy generalized application requirements, use of the table manager simplifies the model implementation layer by making tables available with calculated fields.  The performance overhead risks are outweighed by the benefits, and any performance issues can be mitigated by appropriate resources.

