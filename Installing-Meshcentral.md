### Installing Meshcentral
**Prerequisites**
* Have a active windows VM with access to the internet
* Join the windows VM to a domain. 

**Installation**
* On the a Windows VM, Access the MeshCentral website and pick the installation you want and use the link to download the MeshCentral instillation tool. (The link below says MeshCentral2 but it isn't)
* https://www.meshcommander.com/meshcentral2 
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
* On computers with guis (specifically windows) can login to the website and manually download an agent, after some time a entry will appear on the meshcental webpage showing information related to the computer. 

* On linux based VM, acquiring the agent is a bit different. On a VM like an Xubuntu VM, a user can log on and acquire the unique "Wget" command in the create agent wizard linux option. (avoid the Linux Binary option as it is a manual installation of the agent where the other is the complete package)

 




  