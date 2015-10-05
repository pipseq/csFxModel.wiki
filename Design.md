# PipSeq fxCoreLink Design

## Integration Architecture

![Integration Architecture diagram](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Doc/Integration%20Architecture.jpg)


The main elements of this approach include event handling, implementation of a producer-consumer pattern, table management and a simplified Expert interface.

Integration with the forexConnectAPI and O2GTableManager usage requires an eventing architecture.  For example, to receive Order event add or delete notifications from the O2GOrdersTable, event handlers are registered with order's table.  As add or delete order row events occur, the registered handler methods are called with the order row information.

In the forexCoreLink library, the registration and event handlers are managed.  For an order add event, the order row data of interest is placed on a queue.  A single dedicated thread manages moving the order data from the queue to an internal order dictionary where it remains until an order delete event causes it to be removed.  Orders, trade positions and closed positions are handled in this way.  Offers, or price changes on pairs, are handled with a change notification handler.  The price information is then propagated to subscribers including expert implementations through the priceUpdate() method, and an internal price data model.  The price data model is initialized from the server with historical data for selected pairs, typically 60 bars.  It is then updated with price change events and periodically rolled up into the supported timeframes such as m5 or H1.  An internal timer manages sending time update events for selected timeframes to experts through the timeUpdate() method.



## Assumptions

#### Table Approach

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


#### TA-Lib Usage

There is no standard for technical indicator results, except perhaps for the original author's stated intentions for a given indicator.  When differences appear between indicator implementations we can only try to understand the differences and how they might impact our trading decisions.  Given differences are noted between some FXCM indicator and [TA-Lib](http://ta-lib.org/) indicator results, this [spreadsheet](https://docs.google.com/spreadsheets/d/1dCELcoVrfs9rK6ljvNHy5RYv9RJNCYYceqE1gnAhQ2c/edit?usp=sharing) was created to graphically illustrate the differences found over real data.