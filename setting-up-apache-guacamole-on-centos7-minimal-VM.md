**requirements for centos7 minimal VM**
* at least 2GB ram
* 10 GB of storage space

**settup**
* enable network connection
* give root a password and set up a admin user

**once initial setup config is done**
* best to give the VM a host name and to run updates
* best not to do setup as root, but as a admin user.
###### hostnamectl set-hostname guac
###### yum install -y  epel-release
###### yum update -y
###### yum install nano

**Installing guacamole**
* first thing is to install the necessary tools needed to run and operate Guacamole
* install RPM Fusion, which will provide a repository that includes ffmpeg-devel and its dependencies
###### yum -y localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm

* Now to install the necessary dependencies
###### yum install -y cairo-devel libjpeg-turbo-devel libwebsockets-devel libpng-devel uuid-devel ffmpeg-devel freerdp-devel pango-devel libssh2-devel libvncserver-devel pulseaudio-libs-devel openssl-devel libvorbis-devel libwebp-devel libtool libtelnet-devel freerdp mariadb-server wget tomcat

* Now download the apache guacamole server source code
###### wget https://downloads.apache.org/guacamole/1.1.0/source/guacamole-server-1.1.0.tar.gz
###### tar -xzf guacamole-server-1.1.0.tar.gz
###### wget https://downloads.apache.org/guacamole/1.1.0/binary/guacamole-1.1.0.war

* You can check if everything was downloaded correctly.
###### cd guacamole-server-1.1.0
###### ./configure --with-init-dir=/etc/init.d

**installation**
* Once everything is downloaded 
###### make install
###### ldconfig && cd ~

**Making the system able to work**
* To enable tomcat, mariadb, and guacd to start on VM startup
###### systemctl enable tomcat && systemctl enable mariadb && systemctl enable guacd

* Copy the guacamole web application that was downloaded and put it in the webapps directory
###### cp ~/guacamole-1.1.0.war /var/lib/tomcat/webapps/guacamole.war

* Open the firewall
###### firewall-cmd --permanent --add-port=8080/tcp
###### firewall-cmd --reload


**MySQL setup**
* MySQL will be use to enable apache guacamole to support multiple users and connections.
* follow this sequence of commands.
###### mkdir -p /usr/share/tomcat/.guacamole/{extensions,lib}
###### wget https://cdn.mysql.com//Downloads/Connector-J/mysql-connector-java-5.1.49.tar.gz
###### tar -xzf /mysql-connector-java-5.1.49.tar.gz
###### cp mysql-connector-java-5.1.49/mysql-connector-java-5.1.49.jar /usr/share/tomcat/.guacamole/lib/
###### wget https://downloads.apache.org/guacamole/1.1.0/binary/guacamole-auth-jdbc-1.1.0.tar.gz
###### tar -xzf guacamole-auth-jdbc-1.1.0.tar.gz
###### cp guacamole-auth-jdbc-1.1.0/mysql/guacamole-auth-jdbc-mysql-1.1.0.jar /usr/share/tomcat/.guacamole/extensions/

* start mariadb and tomcat
###### systemctl start mariadb  && systemctl start tomcat

* secure MySQL installation (enter roots password and press Y to follow-up statements)
###### mysql_secure_installation

**Setting up MySQL for guacamoles use**
* need to configure the tables and database scheme so that Guacamole can store connection and user information in the database
* login to MySQL with root's password
###### mysql -u root -p
* enter the following to create the appropriate tables.
###### CREATE DATABASE IF NOT EXISTS guacdb DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
###### GRANT SELECT,INSERT,UPDATE,DELETE ON guacdb.* TO 'guacuser'@'localhost' IDENTIFIED BY 'guacpass' WITH GRANT OPTION;
###### flush privileges;
###### quit

**Linking guacamole and MySQL**
* download and extract the guacamole client, and cat the .sql files to mysql from inside the jbdc folder.
###### wget https://downloads.apache.org/guacamole/1.1.0/source/guacamole-client-1.1.0.tar.gz
###### tar -xzf guacamole-client-1.1.0.tar.gz
###### cat guacamole-client-1.1.0/extensions/guacamole-auth-jdbc/modules/guacamole-auth-jdbc-mysql/schema/*.sql | mysql -u root -p guacdb

**Create the quacomole config file**
###### mkdir -p /etc/guacamole/ && nano /etc/guacamole/guacamole.properties

* Now paste the following into the file (remove the parentheses around Mysql properties)
###### ----------------------------------Insert Into Nano---------------------------------------
* (# MySQL properties)
* mysql-hostname: localhost
* mysql-port: 3306
* mysql-database: guacdb
* mysql-username: guacuser
* mysql-password: guacpass
* #Additional settings
* mysql-default-max-connections-per-user: 0
* mysql-default-max-group-connections-per-user: 0
###### ----------------------------------End Insert Into Nano-----------------------------------

**Editing permitions and setting up a link**
###### chmod 0400 /etc/guacamole/guacamole.properties
###### chown tomcat:tomcat /etc/guacamole/guacamole.properties
###### ln -s /etc/guacamole/guacamole.properties /usr/share/tomcat/.guacamole/
###### chown tomcat:tomcat /var/lib/tomcat/webapps/guacamole.war

* open up the my.cnf file and insert the time zone into the file
###### cd /etc/my.cnf
* add this time zone for the U.S.
###### default-time-zone='-4:00'

**Fixing an permitions confiction**
* there is an permitions issue in SELinux that will prevent guacamole from working. to fix it:
###### setsebool -P tomcat_can_network_connect_db on
###### restorecon -R -v /usr/share/tomcat/.guacamole/lib/mysql-connector-java-5.1.49.jar

**final steps**
* reboot the VM
* once the reboot is done log back into the VM and check the IP address
* Once you know the IP address open up a web browser on a different machine and go to the website
* to get to the website enter
###### https://(ip address of VM):8080/guacamole
* the default username and password to log into guacamole is: guacadmin
 
