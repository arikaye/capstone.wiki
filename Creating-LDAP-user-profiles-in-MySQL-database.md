### Setting Guacamole to auto create LDAP users profiles in MariaDB
* open up the guacamole.properties file (nano /etc/guacamole/guacamole.properties) and add the following line of code in the MySQL configuration settings. 
###### mysql-auto-create-accounts: true

* Now all LDAP users will be have their profiles created automatically. 

* There is one thing to note, the user profile will not be crated until something with the account has been done from the accounts owner or from an admin.  

  