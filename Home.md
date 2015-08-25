Welcome to the csFxModel wiki!

# PipSeq Demo Tutorial

[Under construction]

PipSeq is a forex transactional trading model that connects to the FXCM ForexConnectAPI.
PipSeq supports development of automated forex trading strategies, referred to as experts.  An expert is developed which implements an interface containing the following methods:

* start(), called once upon expert start
* stop(), called once upon expert stop
* timeUpdate(), based on subscription, called periodically corresponding to m1, m5, m15, m30, H1, H4 or D1 timeframes.
* priceUpdate(), called on every price change with the currency pair's current bid and ask.



