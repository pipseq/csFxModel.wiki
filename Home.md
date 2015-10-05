Welcome to the csFxModel wiki!

# PipSeq Demo

PipSeq is a forex transactional trading model that connects to the FXCM ForexConnectAPI.
PipSeq supports development of automated forex trading strategies, referred to as experts.  An expert is developed which implements an interface containing the following methods:

* start(), called once upon expert start
* stop(), called once upon expert stop
* timeUpdate(), based on subscription, called periodically corresponding to m1, m5, m15, m30, H1, H4 or D1 timeframes.
* priceUpdate(), called on every price change with the currency pair's current bid and ask.

The PipSeq trading model is built on .NET and written in c#.  It supports development of experts in c#, IronPython and IronRuby.  The PipSeq Demo demonstrates a simple MACD buy/sell signal generating expert without any trading.  The expert "macdSignal.py" s written in IronPython.  

The PipSeq trading model supports a journaling mechanism that captures historical price and continuous price update information for selected currency pairs.  The journal can be played back exercising the experts with the same behavior they exhibited during the real-time feed.  The PipSeq Demo contains a sample journal allowing the demonstration of the python expert before the user supplies credentials for an account to receive the real-time feed.


## Installation

Load Visual Studio 2015 Community Edition or the most current version on your pc, from https://www.visualstudio.com/downloads/download-visual-studio-vs.  Add the Python Tools for Visual Studio package found at http://microsoft.github.io/PTVS/.

Download a zip of the PipSeq Demo project from https://github.com/pipseq/csFxModel.

Double click on the PipSeq.sln file in the root folder.

Before building the solution, required libraries must be added.  Two of the libraries (NewtonSoft and IronPython) are managed by NuGet, installs and updates should be handled automatically during the build.  If after the build you are missing references to these libraries perform a NuGet reinstall as described below.


Download the TicTacTec.TA.Library (Open-Source Managed .NET, TA-Lib on .NET), go to http://ta-lib.org/hdr_dw.html and download ta-lib-0.4.0-msvc.zip.  Extract the TA-Lib-Core.dll from the ta-lib-0.4.0-msvc.zip\ta-lib\dotnet\src\Debug directory.  An easy way to manage this library is to create a "lib" folder in the solution folder placing the TA-Lib-Core.dll there.  If the references don't already exist, manually update the TA-Lib-Core references in the References of the fxCoreLink, fxCoreLinkTests and fxModelDemo projects.

Finally, download the ForexConnectAPI from the DailyFX /Forum Home/Automated Trading/FXProgrammers/ForexConnect/ ForexConnect API at 
http://www.dailyfx.com/forex_forum/forexconnect/392705-forexconnect-api-subscribe-updates-3.html, go to the last page of the thread to get the latest stable release of Win64.  As of this writing the most recent post with release details was 06/26/2014.  Run the install.

If you install APIx64 binaries there is no need to change project references.  If you install APIx86, you must manually update the fxcore2 references in the properties for the fxCoreLink and fxModelDemo projects to point to your installed location for fxcore2.dll, something like C:\Program Files (x86)\Candleworks\ForexConnectAPIx86\bin\net\dotnet40\fxcore2.dll.  Another setup step is required to get all the libraries for runtime.  Right-mouse button click on the fxModelDemo project and select Properties at the bottom.  The properties page opens, make sure the properties resemble those seen here.  Note the assumption for an x64 architecture.

![Build page settings](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Install/BuildSettings.JPG)

Add the post build step to the Build Events properties like those seen here.  If you installed forexConnectAPI in the standard location you should not need to add or change any properties.

![Post build event copy files](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Install/BuildPostEvent.JPG)

Now, build the solution by selecting main menu Build/Rebuild Solution.


##### NuGet Reinstall

Take this step only if you have issues with the libraries managed by NuGet.

Open the NuGet Package Manager from the right-mouse-button context menu on Solution'PipSeq' in the Solution Explorer.  By installing or updating at this level all projects are handled.  

Search for "IronPython" (the open-source implementation of Python), and select it.  Projects referencing IronPython are already selected, choose "Uninstall" and when completed, choose "Install."  This will update all the library references in the solution and managed through the "Packages" folder in the solution folder.

Next, search for NewtonSoft.Json (Json.NET JSON framework), select it and perform the reinstall.  This will update all the library references in the solution.


## Run the Demo

Run the demo by clicking the Start button.  

<!-- COMMENTED
You should see this message box because login credentials have not been supplied yet, click OK,

![Login failed message](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/WarnLoginFailSim.JPG)
-->

This is the initial PipSeq Demo UI,

![Demo initial screen](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/DemoInitial.JPG)

Exercise the expert by replaying the included journal.  Under "Select pairs" click "Clear all" then check just the AUD/JPY pair at the top of the list.  Under "Journal" select the "Read" radio button.  Under "Python expert" click "Run".  You should see the following activity in the bottom display,

![Running the demo from the journal](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/DemoRunRead.JPG)

To run a c# expert, click the "Stop Experts" button, then in the "C# expert" dropdown, choose the MACD Expert Strategy, then click the "C# expert" "Run" button.  You should see the following,

![Running the demo from the journal](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/DemoRunReadCS.JPG)

To run a c# expert across more than one pair, uder "Select pairs" click "Select all".  Click the "Stop Experts" button to stop the previous run.  With the MACD Expert Strategy still selected click the "C# expert" "Run" button.  You should see the following,

![Running the demo from the journal](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/DemoRunReadCS2.JPG)




