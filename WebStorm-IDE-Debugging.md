### Setup a Debug Profile
A few configuration steps need to be taken in order to allow full debugging from within the web browser.  It is recommended to use Google Chrome, support for Mozilla Firefox is also available in WebStorm.

![Open Debug Menu](http://staging.geodata.doit.maryland.gov/Documents/Images/7-WebStorm-DebugConfig.png)

Add a New Configuration Profile.
![Create New Debug Profile](http://staging.geodata.doit.maryland.gov/Documents/Images/8-WebStorm-DebugConfig.png)

Select a Remote Configuration.
![New Debug Profile](http://staging.geodata.doit.maryland.gov/Documents/Images/9-WebStorm-DebugConfig.png)

Set the URL to the virtual directory of your application that is running through IIS.  Make sure to turn on "Check that no other instances are running." 
![Debug](http://staging.geodata.doit.maryland.gov/Documents/Images/10-WebStorm-DebugConfig.png)

Lastly, an extension must be added to Chrome.  It is available in the Google Chrome Web Store\[https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji](here).
![Chrome Web Store](http://staging.geodata.doit.maryland.gov/Documents/Images/JetBrains%20IDE%20Support-Chrome%20Webstore.png)

To run the code, push the Debug button in the toolbar.
![Debug Example](http://staging.geodata.doit.maryland.gov/Documents/Images/11-WebStorm-Debug.png)

### **Troubleshooting the Debugger**

1.  If WebStorm cannot find the Google Chrome executable file:

![Debug Error](http://staging.geodata.doit.maryland.gov/Documents/Images/12-WebStorm-Debug-ChromeError.png)

Open the Settings Menu.
![Setting Menu](http://staging.geodata.doit.maryland.gov/Documents/Images/13-WebStorm-Debug-ChromeFix.png)

Set the web browser executable.
![Web Browser Executable](http://staging.geodata.doit.maryland.gov/Documents/Images/14-WebStorm-Debug-ChromeFix.png)

2.  If the debugger cannot reach your break points.

![Reach Breakpoint Failed](http://staging.geodata.doit.maryland.gov/Documents/Images/17-WebStorm-Debug-ChromeFix.png)

Follow the URL reference prompt when hovering over a break point.
![Set URL reference.](http://staging.geodata.doit.maryland.gov/Documents/Images/18-WebStorm-Debug-ChromeFix.png)

Here is a fully capable debugging example:
![Full Debug Example](http://staging.geodata.doit.maryland.gov/Documents/Images/19-WebStorm-Debug-ChromeFix.png)



***