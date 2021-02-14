### Installing LDAP on Guacamole
**prerequisite**
* Have a AD set up that the guacamole is connected too.
* Make sure there is internet access.

**before LDAP jar install**
* create a lib and exstention folders in the guacamole directory on the centos VM
###### mkdir /etc/guacamole/lib
###### mkdir /etc/guacamole/extensions

* download the LDAP tar folder
###### wget https://downloads.apache.org/guacamole/1.1.0/binary/guacamole-auth-ldap-1.1.0.tar.gz
###### tar -xzf guacamole-auth-ldap-1.1.0.tar.gz 

* copy the jar file into the guacamole extensions folder
###### cp guacamole-auth-ldap-1.1.0/guacamole-auth-ldap-1.1.0.jar /etc/guacamole/extensions

