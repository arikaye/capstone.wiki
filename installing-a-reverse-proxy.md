## Installing a reverse proxy on Guacamole CentOS 7 VM

**install nginx reverse proxy**
###### sudo yum install nginx

* start nginx and enable it to start on boot
###### sudo systemctl start nginx
###### sudo systemctl enable nginx

* add services and ports to the firewall
###### sudo firewall-cmd --permanent --zone=public --add-service=http 
###### sudo firewall-cmd --permanent --zone=public --add-service=https
###### sudo firewall-cmd --permanent --zone=public --add-port=443/tcp
###### sudo firewall-cmd --permanent --zone=public --add-port=80/tcp 
###### sudo firewall-cmd --reload

**Self assigning a certificate**
* create a privet folder in the ssl direcitory
###### mkdir /etc/ssl/private/

* enter the command to generate a certificate for quacamole
###### openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/guacamole-selfsigned.key -out /etc/ssl/certs/guacamole-selfsigned.crt

* add the correct information into each field.
![image](https://user-images.githubusercontent.com/47860515/97016721-14ab4100-151b-11eb-8b9c-84878f68a2f0.png)

**configuring Nginx**

* now create a file in the conf.d directory enabling ngnix to forward the user to the quacamole URL. 
###### nano /etc/ngnix/conf.d/quacamole.conf

* enter the following into the file (guacamole.example.com will be the ip of the guacamole server.
__________________ 

 server {

	listen 80;

	server_name guacamole.example.com;

	return 301 https://$host$request_uri;
 }

 server {

 	listen 443 ssl;

	server_name guacamole.example.com;

	root /var/www/html;

	index index.html index.htm index.nginx-debian.html;
    
    	ssl_certificate /etc/ssl/certs/guacamole-selfsigned.crt;
	ssl_certificate_key /etc/ssl/private/guacamole-selfsigned.key;

	ssl_protocols TLSv1.2 TLSv1.3;
	ssl_prefer_server_ciphers on; 
	ssl_dhparam /etc/nginx/dhparam.pem;
	ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384;
	ssl_ecdh_curve secp384r1;
	ssl_session_timeout  10m;
	ssl_session_cache shared:SSL:10m;
	resolver 192.168.42.129 8.8.8.8 valid=300s;
	resolver_timeout 5s; 
	add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";
	add_header X-Frame-Options DENY;
	add_header X-Content-Type-Options nosniff;
	add_header X-XSS-Protection "1; mode=block";

	access_log  /var/log/nginx/guac_access.log;
	error_log  /var/log/nginx/guac_error.log;

	location / {
		    proxy_pass http://guacamole.example.com:8080/guacamole/;
		    proxy_buffering off;
		    proxy_http_version 1.1;
		    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		    proxy_set_header Upgrade $http_upgrade;
		    proxy_set_header Connection $http_connection;
		    proxy_cookie_path /guacamole/ /;
	}

}
________________

* now create a Deffie-Hellman certificate to sercure key exchange
###### openssl dhparam -dsaparam -out /etc/nginx/dhparam.pem 4096

* restart the nginx service
###### systemctl restart nginx

**changing selinux settings**

* use the command and change SELINUX=enforcing to SELINUX=permissive otherwise you will get a 502 error
###### nano /etc/selinux/config 

* reboot the VM.

* once the reboot is done, in a web browser go to the website at https://(guacamole-ip/name)