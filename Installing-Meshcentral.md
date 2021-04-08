### Installing Meshcentral
**Prerequisites**
* Have a active windows VM with access to the internet
* Join the windows VM to a domain. 

**Installation**
* On the a Windows VM, Access the MeshCentral installation pdf and use the link on it to download the Meshcentral instillation tool.
* https://info.meshcentral.com/downloads/MeshCentral2/MeshCentral2InstallGuide.pdf
* Input all the information need to complete installation.
* Do not press finish when the installer tool is done.

**Creating a Admin-User in Meshcentral**
* When the installer tool is finished installing Meshcentral go to the link provided by it. This will bring you to the MeshCentral login page.
* Press create account (this account will be the automatically made a admin account but it only works once)
* Once an account have been created you will be brought to the meshcentral dashboard.

**accessing the webpage**
* The Meshcentral web page can be accessed from other computers on the domain by going to the VM's IP address (http://10.0.20.13).

**setting up agents**
* in order to add a computer for mesh central to manage a computer an agent must be installed on the computer.
* On computers with guis can login to the website and manually download an agent, after some time a entry will appear on the meshcental webpage
* For command-line computers they need to enter a specific wget command which is provided when setting up a new agent on the web-browser(the binary option). to easily copy over the command, it may be best to shh from a computer that can access the web-browser to the target computer and copy-paste the command. 
* After you download the agent that you need to chmod the file
###### chmod 755 meshagent
* then once that is done you need to install the agent
###### ./meshagent -install
* now you can connect to meshcentral 
###### ./meshagent -connect

 




  