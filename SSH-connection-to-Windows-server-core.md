## Setting up a SSH connection to a Windows server core VM 
**Create the windows server core vm**
**Setup**
* give the Administrator a password
* default settings are good

**Installing sshd service**
* open a PowerShell promt
###### cd C:\Windows\system32\powershell\v0.1\
###### C:\Windows\system32\powershell\v0.1\powershell.exe

* install the OpenSSH server package from that PowerShell interface
###### Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

* enable the sshd server and the ssh agent
###### Set-Service sshd -Startuptype Automatic
###### Set-Service ssh-agent -Startuptype Automatic
###### Start-Service sshd
###### Start-Service ssh-agent

**In Guacamole**
* create the ssh connection from the connection creation GUI
* fill in the hostname and port section
* do not put anything in the username or password area (anything other than Administrator credentials will not be able to ssh to the VM)
* open up the connection and enter the Administrators account credentials. 