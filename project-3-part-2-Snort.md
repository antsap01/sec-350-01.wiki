## **Before Snort install**

Before you install snort you have to make some changes to jump and to the firewall.
 
For jump install vsftpd by using the command _sudo apt install -y vstftpd_

once installed start the service. 

For edge01, create some rules that allow ICMP through the LAN-to-DMZ and the DMZ-to-LAN firewalls as well as create a rule that allows FTP to jump from the LAN-to-DMZ firewall

These rules will look like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/ea6efedf-4a75-4b36-82da-3c162ba9e89f)

![image](https://github.com/antsap01/sec-350-01/assets/113813026/caaa3531-7bd0-4410-9d29-9ed74422a618)

__**note:**__ if this isn't working go into jump and run the command _sudo ufw 21/tcp_

## **Installing Snort onto Zeek**

run the commnand _sudo apt install -y snort_

set the HOME_NET to 172.16.50.0/29 and the interface to ens160

if you miss the HOME_NET prompt you can make this change also in the snort.conf file which is located in /etc/snort


