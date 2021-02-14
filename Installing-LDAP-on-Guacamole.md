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



