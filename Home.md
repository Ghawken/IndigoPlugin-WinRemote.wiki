# WinRemote Plugin

This is a plugin for Indigodomo that aims to create any Windows Computer as a IndigoDomo device.
To do this we need two way communication back and forward to indigo.  This is achieved through running a simple server with this plugin on Indigo and a separate windows tray-up to periodically communicate back to the Indigo Server.

(other Windows methods such as WMI communication etc.etc. were trialled but were very difficult to set up in my one case let alone others and I abandoned this approach)

The two apps - One Indigo Server, One Windows Computer - communicate through a single port
This Defaults to port 9123
