# WinRemote Plugin

This is a plugin for Indigodomo that aims to create any Windows Computer as a IndigoDomo device.
To do this we need two way communication back and forward to indigo.  
This is achieved through running a simple server with this plugin on Indigo and a separate windows tray application to periodically communicate back to the Indigo Server.

(other Windows methods such as WMI communication etc.etc. were trialled but were very difficult to set up in my one case let alone others and I abandoned this approach)

The two apps - One Indigo Server, One Windows Computer - IndigoPlugin Communicator - communicate through a single port
This Defaults to port 9123.

## Setup

To setup install the WinRemote IndigoPlugin on your Indigo Server.  Select the port to use/Defaults to 9123.  
Leave it at Default.

For the plugin to work - the Windows Application needs to be able to 'talk' to the Indigo Server on this port.  Both Indigo Mac and the Windows Computer must allow communication or traffic through firewall on this port.
Open up Firewalls to either this port or this app to allow this.

Once the WinRemote plugin is installed on the Mac.  Enable it.
Create a Devices Directory Called "Windows Computers"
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
Application should open a window for you to enter you Indigo Server details IP address, and the Port you have set within the Indigo Mac Plugin (defaults to 9123)




