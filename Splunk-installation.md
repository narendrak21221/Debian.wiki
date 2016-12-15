Splunk Forwarder Installation:

https://www.splunk.com/en_us/download/universal-forwarder/thank-you-for-downloading.html

Download the Package:

wget -O splunkforwarder-6.5.1-f74036626f0c-linux-2.6-amd64.deb 'https://www.splunk.com/bin/splunk/DownloadActivityServlet?architecture=x86_64&platform=linux&version=6.5.1&product=universalforwarder&filename=splunkforwarder-6.5.1-f74036626f0c-linux-2.6-amd64.deb&wget=true'

dpkg -i splunkforwarder-6.5.1-f74036626f0c-linux-2.6-amd64.deb

Start the splunk forwarder.

/opt/splunkforwarder/bin/splunk start

It will give you License Agreement, Click Enter to Read Terms and Conditions. Once its done, Splunk Installtion is done.



***http://nolabnoparty.com/en/setup-ossec-with-splunk/***


*** uninstall splunkUF****
https://docs.splunk.com/Documentation/Forwarder/6.5.1/Forwarder/Uninstalltheuniversalforwarder