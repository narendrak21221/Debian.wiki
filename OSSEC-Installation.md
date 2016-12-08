OSSEC Installation Steps:

Ref:https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ossec-security-notifications-on-ubuntu-14-04


Update packages.

$apt-get -y upgrade

$apt-get install build-essential inotify-tools ntp

$systemctl start ntp $wget -U ossec http://www.ossec.net/files/ossec-hids-2.8.1.tar.gz $wget -U ossec http://www.ossec.net/files/ossec-hids-2.8.1-checksum.txt

$md5sum -c ossec-hids-2.8.1-checksum.txt

$sha1sum -c ossec-hids-2.8.1-checksum.txt

$tar xf ossec-hids-2.8.1.tar.gz

$cd ossec-hids-2.8.1

$vi active-response/host-deny.sh

*****************Edit both lines to remove the spaces on either side of the = sign so the code block looks like this.

TMP_FILE=`mktemp /var/ossec/osse

TMP_FILE="/var/ossec/ossec-hosts.`cat /dev/urandom | tr –d *******************************

this file should look something like this

# Deleting from hosts.deny

elif [ "x${ACTION}"="xdelete" ]; then

lock;

TMP_FILE=`mktemp /var/ossec/ossec-hosts.XXXXXXXXXX`

if [ "X${TMP_FILE}" = "X" ]; then

# Cheap fake tmpfile, but should be harder then no random data

TMP_FILE="/var/ossec/ossec-hosts.`cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -1 `"

fi

if [ "X$UNAME" = "XFreeBSD" ]; then

cat /etc/hosts.allow | grep -v "ALL : ${IP} : deny$"> ${TMP_FILE}

mv ${TMP_FILE} /etc/hosts.allow

else

cat /etc/hosts.deny | grep -v "ALL:${IP}$"> ${TMP_FILE}

cat ${TMP_FILE} > /etc/hosts.deny

rm ${TMP_FILE}

fi

unlock;

exit 0;

Install after making changes

$./install.sh

It will ask you for Options like Language and Path where you want to install,Kind of installation (server,agent,local,hybrid or help).

You can select for email notification if you want to or click No.

It ask for several options like integrity check andfirewall-drop etc.

Once you have selected all the options you want, You will get final option to make changes.