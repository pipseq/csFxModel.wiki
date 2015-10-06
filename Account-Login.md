## Add User Credentials to Properties

Locate the properties.xml file in the var\config folder.

![Config folder](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/ConfigFolder.JPG)

Open the properties.xml file in a text editor.  Here is a new properties.xml file.

![Properties file](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/NewConfig.JPG)

Please have your FXCM demo account user name and password ready.  If you need new credentials, go to [FXCM](http://www.fxcm.com/) and select the Practice Account tab at the top.  Follow the directions to obtain your demo account credentials.

Enter your demo account credentials into the properties.xml file as seen here.

![Account config](https://github.com/pipseq/csFxModel-Training/blob/master/PipSeqDemo/Run/DemoAcctConfig.JPG)

Save the properties.xml file back to the var\config folder.  Restart the PipSeq demo, it should login to your account.  If there is any issue, a dialog box will be displayed with a description.

This same process is used to configure a live trading account, an account you have funded.  When entering live account credentials the connection type is "Real".  IMPORTANT--the credentials (user name and password) are not encrypted in the properties file, take care to safeguard access to this information.  T