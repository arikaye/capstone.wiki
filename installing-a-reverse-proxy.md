## Installing a reverse proxy on Guacamole CentOS 7 VM

**install nginx reverse proxy**
###### sudo yum install nginx

* start nginx and enable it to start on boot
###### sudo systemctl start nginx
###### sudo systemctl enable nginx

* add services to the firewall
###### sudo firewall-cmd --permanent --zone=public --add-service=http 
###### sudo firewall-cmd --permanent --zone=public --add-service=https
###### sudo firewall-cmd --reload

**Self assigning a certificate**
* create a privet folder in the ssl direcitory
###### mkdir /etc/ssl/private/

* enter the command to generate a certificate for quacamole
###### openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/guacamole-selfsigned.key -out /etc/ssl/certs/guacamole-selfsigned.crt

* follow the steps to sign the certificate.

