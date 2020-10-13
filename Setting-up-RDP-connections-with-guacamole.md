## Setting up RDP connections
**building a Windows VM**
* create a VM with a windows iso, (may need to create a base VM without an OS, then before you boot it up point the CD-ROM to the ISO file.)
* have at least 20GBs of space allocated to it.
* needs to have GUI

**turn on RDP**
* can be found in system properties

**In guacamole**
* create a new connection
* set the connection type to RDP
* enter the right information (you don't need the username an password entered into the connection information. if you don't put it in you will be prompt for login when you connect.)
* turn on Ignore Certificate.

**Disconnecting**
* to disconnect, simply go to where log out would be in the start menu and instead press disconnect.

**benefits**
* By using the guacamole RDP connection from the local machine, you have the ability to copy paste right into the VM through guacamole.