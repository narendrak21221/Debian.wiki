# Welcome to the Debian wiki!


*******If you want to login to Debian user using EC2 Instance*******

SSH to Debian instances as user admin using your SSH key, and then sudo -i to gain root access

SSH to Redhat  instances as user ec2-user using your SSH key, and then sudo bash to gain root access

************* 


https://wiki.debian.org/Cloud/AmazonEC2Image/Jessie


https://www.cyberciti.biz/faq/debian-linux-install-openssh-sshd-server/ --ssh


https://www.cyberciti.biz/tips/linux-pam-configuration-that-allows-or-deny-login-via-the-sshd-server.html --PAM configuration.

/etc/ssh/sshd_config ---- to enable ssh of new server.

edit PermitRootLogin yes

/etc/init.d/ssh restart.


*******when you get remove an entry from known_hosts
----Add correct host key in /afs/ir/users/b/a/babu/.ssh/known_hosts to get rid of this message.

~/.ssh$ vi known_hosts

become root first and then pwd is your home directory.
cd .ssh
vi known_hosts
delete additional host names.

