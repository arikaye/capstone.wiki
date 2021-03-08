## Research on alternate software for remote connections
(Looking at two main aspects installation and automation capabilities)
### MeshCentral
* The Installation process is relatively straight forward utilizing a setup wizard when being installed on a Windows OS, and it can be installed on ubuntu.
* Automation is another story. It is possible to import data directly into the database, however whenever you do so it will replace the data on the database, not add to it. Another possible form of automation is the creation of automated tasks formed within MeshCentral, using Meshctrl an administrator can automatically Create and remove user accounts, automate the creation of device groups and get information on existing device states to feed this data into other software.
* [MeshCentral User Guide](https://info.meshcentral.com/downloads/MeshCentral2/MeshCentral2UserGuide-0.2.9.pdf)
* [MeshCentral Installation Guide](https://info.meshcentral.com/downloads/MeshCentral2/MeshCentral2InstallGuide.pdf)
* [MeshCentral Meshctrl automation reference](https://meshcentral2.blogspot.com/2019/08/meshcentral2-meshctrl-windows-services.html)   

### Myrtille
* The installation for Myrtille was difficult to find but I'm not sure if this is one that we should even look into. From the guide, it says that Myrtille on Windows 10, is limited to 10 simultaneous connections only - across all http sessions. 
* Automation in the same boat as I can find anyone asking about automating it, let alone if it has the capability or not.
* [Myrtille documentation](https://github.com/cedrozor/myrtille/blob/master/DOCUMENTATION.md)  

### Remotely
* Installing Remotely dose not seem as straight forward as the others. It can be installed on a Windows 10 and Ubuntu, however it requires "ASP.NET Core". 
* While I have not found anything regarding automation, the setup of Remotely uses Visual Studio 2019. So there is a possibility that it can be automated.
* [Remotely Documentation](https://github.com/lucent-sea/remotely)   

### NoVNC
* NoVNC seems to be the simplest to install and it can be put on windows or Ubuntu. It apparently act like apache guacamole as most of the configuration setting are done by from a web browser.
* NoVNC might be able to have automation capabilities, from reading some discussion pages, users are tying to allow multiple users to run through NoVNC, Though the thing that still puzzles me is that NoVNC dose not need a database to operate. If NoVNC can be automated, we need to figure out where data is being saved.
  
* [NoVNC Documentation](https://github.com/novnc/noVNC)
* [NoVNC Installation](https://quickbox.io/knowledge-base/how-to-install-use-novnc/)
* [NoVNC user automation blog post 1](https://github.com/novnc/websockify/issues/297)
* [NoVNC admin customization](https://hpc-wiki.info/hpc/Admin_Guide_Customizeable_Remote_Desktop_with_NoVNC)