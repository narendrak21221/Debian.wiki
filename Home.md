# Welcome to the Debian wiki!

https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-debian-8

http://cdimage.debian.org/mirror/cdimage/archive/7.11.0/amd64/iso-dvd/

*******If you want to login to Debian user using EC2 Instance*******

SSH to Debian instances as user admin using your SSH key, and then sudo -i to gain root access

SSH to Redhat  instances as user ec2-user using your SSH key, and then sudo bash to gain root access

************* 


https://wiki.debian.org/Cloud/AmazonEC2Image/Jessie


https://www.cyberciti.biz/faq/debian-linux-install-openssh-sshd-server/ --ssh


***** Change hostname of Debian

vi /etc/hostname
/etc/init.d/hostname.sh start

****

** change ip of Debian****

vi /etc/network/interfaces
/etc/init.d/networking restart

*****
*****https://wiki.debian.org/NetworkConfiguration****
https://www.cyberciti.biz/tips/linux-pam-configuration-that-allows-or-deny-login-via-the-sshd-server.html --PAM configuration.

/etc/ssh/sshd_config ---- to enable ssh of new server.

edit PermitRootLogin yes

/etc/init.d/ssh restart.



**** ssh enable remove an entry from known_host


Cd ~/.ssh
Vi known_hosts
Find ur entry and delete


nslookup hostnmae 

gives you assigned ip..(do in any vm that is connected in network)



****Apache2:****

--you can use this commands if you are getting errors in apache2 starting..

t looks like your apache installation has broken... Please try reinstalling apache by running the following commands in the terminal:

sudo apt-get purge apache2
sudo apt-get install apache2
***********

****commands to change ssh version******
dpkg -i openSSH_6.0p1
  apt-get remove openssh-server
  wget http://mirror.aarnet.edu.au/pub/OpenBSD/OpenSSH/portable/openssh-6.7p1.tar.gz
  tar -xvf openssh-6.7p1.tar.gz
   cd openssh-6.7p1/
  ./configure --prefix=/usr --sysconfdir=/etc/ssh --with-md5-passwords --with-privsep-path=/var/lib/sshd
  make install
  sshd -V
