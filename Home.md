Welcome to the csFxModel wiki!

# PipSeq Demo

[Under construction]

PipSeq is a forex transactional trading model that connects to the FXCM ForexConnectAPI.
PipSeq supports development of automated forex trading strategies, referred to as experts.  An expert is developed which implements an interface containing the following methods:

* start(), called once upon expert start
* stop(), called once upon expert stop
* timeUpdate(), based on subscription, called periodically corresponding to m1, m5, m15, m30, H1, H4 or D1 timeframes.
* priceUpdate(), called on every price change with the currency pair's current bid and ask.

The PipSeq trading model is built on .NET and written in c#.  It supports development of experts in c#, IronPython and IronRuby.  The PipSeq Demo demonstrates a simple MACD buy/sell signal generating expert without any trading.  The expert "macdSignal.py" s written in IronPython.  

The PipSeq trading model supports a journaling mechanism that captures historical price and continuous price update information for selected currency pairs.  The journal can be played back exercising the experts with the same behavior they exhibited during the real-time feed.  The PipSeq Demo contains a sample journal allowing the demonstration of the python expert before the user supplies credentials for an account to receive the real-time feed.


## Installation

Load Visual Studio 2015 Community Edition or the most current version.

Download a zip of the PipSeq Demo project from 
