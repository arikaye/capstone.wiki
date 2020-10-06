(need another computer to set up a connection to,[ for this I have 2 centos 7 minimal Vms ])
* Vms:Dummy1 & Dummy2
* users: Tester1 & Tester2

## setting up a connection in Guacamole
* go to setting -> connections -> new connection
* input the appropriate data to connect to the VM.
* press save
*note: not all fields need to be filled in, just the essentials to stablish the connection like IP, user, port, connection type, and password.
*note: in the Vms on my local computer, I used root to log in instead of the username tester1.

## on the CentOS Vms
* for Centos machines make sure sshd is running
###### systemctl start sshd
* open port 22 on the VM
###### firewall-cmd --zone=public --add-port=22/tcp --permanent
###### firewall-cmd reload

## once that is all done
* go back to the guacamole home page and click on your newly created connection to connect.
* to close the connection type "exit"