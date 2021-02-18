### Installing LDAP on Guacamole
**prerequisite**
* Have a AD set up that the guacamole is connected too.
* Make sure there is internet access.

**LDAP jar install**
* download the LDAP tar folder
###### wget https://downloads.apache.org/guacamole/1.1.0/binary/guacamole-auth-ldap-1.1.0.tar.gz
###### tar -xzf guacamole-auth-ldap-1.1.0.tar.gz 

* copy the jar file into the guacamole extensions folder
###### cp guacamole-auth-ldap-1.1.0/guacamole-auth-ldap-1.1.0.jar /usr/share/tomcat/.guacamole/extensions/

**On AD server**
* go to AD users and computers and create two organizational units in the doamin: (Accounts_Service & Accounts_Users)

* In the Accounts_Service OS, Create a user called "ad_binder" with a password and make sure this user is part of the domain-admins group.

* In the Accounts_Users OS, put in a few domain users with passwords.
**Back on Guacamole VM**

* Go to the guacamole.properties file (cd /etc/guacamole/guacamole. properties) and add all the lines edit it to look like the image below.
* ![image](https://user-images.githubusercontent.com/47860515/107885354-bd651e00-6ec7-11eb-8126-52dc74f4811c.png)

* Restart the Guacamole VM
* Once restart is complete, open a web browser and go to the guacamole web page and log in via a account in the Accounts_Users OS created earlier. 
 
**populating Guacamole with AD users**

* Create a user with admin privileges on guacamole (give permition to everything)as guacadmin or another admin user. once done log out of guacamole, and do not log back in.
* On AD create a user with the identical name as the user you created on guacamole but with a different password in the Account_Users OS.
* (note: you can't do this with the guacadmin user account if you have logged in with it previously )
* With this new user, login to guacamole using the password set on AD, that will authorize this user as a LDAP user, and then populate the users with every user in the Account_Users OS.

**Setting up the group policy**
* To allow for users to connect to other windows VMs, users  need to be part of the Remote Desktop users group. The easiest way to do that is with a group policy.

* First create a new security group called "guac-users", and put everyone in the Accounts_Users OU in it.
* Then go to Group policy management and create a new group policy called "guac_users_GP" under your domain. 
* Right click the new policy and select Edit, then navigate to “Computer Configuration” -> “Policies” -> “Windows Settings” -> "Security Settings” and then right click “Restricted Groups” and select “Add Group”. 
* Now select the guac_users group that was just made. 
* Assign the group as a member of the Remote Desktop Users group.
* Press Apply and everything should be all set.  


