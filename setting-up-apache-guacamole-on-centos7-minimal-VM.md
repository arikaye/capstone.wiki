**requirements for centos7 minimal VM**
* at least 2GB ram
* 10 GB of storage space

**settup**
* enable network connection
* give root a password and set up a admin user

**once initial setup config is done**
* best to give the VM a host name and to run updates
###### hostnamectl set-hostname guac
###### yum install -y  epel-release
###### yum update -y

**installing guacamole**
* first thing is to install the necessary tools needed to run and operate Guacamole
* install RPM Fusion, which will provide a repository that includes ffmpeg-devel and its dependencies
###### yum -y localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm

* now to install the necessary dependencies
###### yum install -y cairo-devel libjpeg-turbo-devel libwebsockets-devel libpng-devel uuid-devel ffmpeg-devel freerdp-devel pango-devel libssh2-devel libvncserver-devel pulseaudio-libs-devel openssl-devel libvorbis-devel libwebp-devel libtool libtelnet-devel freerdp mariadb-server wget tomcat 
