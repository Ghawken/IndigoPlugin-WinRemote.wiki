# WinRemote Plugin

![](https://github.com/Ghawken/IndigoPlugin-WinRemote/blob/master/WinRemote.indigoPlugin/Contents/Resources/icon.png)

This is a plugin for Indigodomo that aims to create any Windows Computer as a IndigoDomo device.
To do this we need two way communication back and forward to indigo.  
This is achieved through running a simple server with this plugin on Indigo and a separate windows tray application to periodically communicate back to the Indigo Server.

eg.
![](https://image.ibb.co/buKiiS/Taskbar_Windows.png)

(other Windows methods such as WMI communication etc.etc. were trialled but were very difficult to set up in my one case let alone others and I abandoned this approach)

The two apps - One Indigo Server, One Windows Computer - IndigoPlugin Communicator - communicate through a single port
This Defaults to port 9123.

## Setup

To setup install the WinRemote IndigoPlugin on your Indigo Server.  Select the port to use/Defaults to 9123.  
Or leave it at Default.

For the plugin to work - the Windows Application needs to be able to 'talk' to the Indigo Server on this port.  Both Indigo Mac and the Windows Computer must allow communication or traffic through firewall on this port.
Open up Firewalls to either this port or this app to allow this.

Once the WinRemote plugin is installed on the Mac.  Enable it.

Ideally create a Devices Directory Called "Windows Computers"
When new Windows Computer devices are created they will be placed here.  
Once created, they can be moved/renamed etc as needed.

### On Windows Computer

Run Installer for your version of Windows (32bit or 64bit).  If not sure just use 32bit - not sure there is any practical difference.
The Installer also creates a startup entry so app will run on Startup.

Next run the IndigoPlugin Communicator app.

This application requires .Net 4.6 installed to run.
(standard on Windows 10, separate install on some Windows 8)
If needed it will prompt for download, download, install and run again.  (doesn't need restart)

As the Application is not set up will need a few settings entered.

![](https://image.ibb.co/ftjG3S/Indigo_Plugin_Communicator.png)

Application should open a window for you to enter you Indigo Server details IP address, and the Port you have set within the Indigo Mac Plugin (defaults to 9123)
eg. 
IndigoServer IP - 192.168.1.6  -- Enter Yours
Port - Defaults to 9123
Should Enter 192.168.1.6:9123

Once enter press the Connect Button.
Should connect to running WinRemote Indigo Plugin on Indigo Server
(If any error messages will display below - most likely are failure to connect because of incorrect IP/Ports or firewall based settings.)
Once connected, choose Debug Log options and click Save
(this will be the last time you see this window)
Double click the taskbar icon to make disappear/reappear

Now you should see a little indigo icon in the Windows Taskbar.  
See here:
Hover mouse over and you will see connected and the time of last communication.
eg
![](https://image.ibb.co/hohQxn/Taskbar_Windows_Hover.png)


## Back to Indigo Mac Server

Now on the Mac server within the 'Windows Computers' folder or the main device folder you should see a new 'Windows Computer' Device.
This has the following states

![](https://image.ibb.co/kjPG3S/Mac_Device_States.png)


* CPU - Current cpu usage
* ForegroundApp - the Current Application that has focus/is in the Foreground
* MemFree - Memory free
* deviceIsOnline - true/false
* Hostname - Name of the Computer
* IP Address - Current IP Address of the computer
* MACaddress - the MAC address of the Network device communicating with the IndigoServer
* pendingCommands - list of current pending commands (only one at once is supported)

_(some of these settings take a few minutes to be calculated, pulled, particularly the MAC address)_

## Actions

![](https://image.ibb.co/evZiiS/Mac_Action_States.png)

You will notice there is also a Turn On/Turn Off button control for this new Windows Computer.
This is also duplicated in a Action Group for Turn-On/Turn-Off

This will Turn-Off the selected computer within 10seconds with a 10 second warning.
Turn-On uses the MacAddress to send a Wake-On-Lan signal to that computer.
(The computer must be able to response to WOL signals which require sometimes BIOS settings/Windows Network Settings changes)

**Other Actions include**
Send Message - this will pop up and Send Message to the selected Computer(s)
e.g Windows 8  (Windows 10 is more impressive in my mind)
![](https://image.ibb.co/dA2Eq7/Windows_Msg_Win8.png)

The message and the commands (with exception of Turn-On) will be sent at the next communication (every 60 seconds)

Coming soon.....







