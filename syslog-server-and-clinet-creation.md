**Configuring rsyslog services on log01:**

Adding firewall rules for port 514 tcp and 514

Just like how ports 80 and 443 were added, we are going to use the same commands to add ports 514/tcp and 514/udp: these commands are 

_Sudo firewall-cmd --permanent --add-port=514/tcp _
_Sudo firewall-cmd --permanent --add-port=514/udp_
_Sudo firewall-cmd --reload _

To check if this worked run the command _sudo firewall-cmd --list-all _(output will look like this)

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e87f5b1e-a192-4471-95bc-44cb946e4be7)


After this go into cd into /etc directory and make edits to the rsyslog.conf file. 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/f7c37cee-58eb-45c3-a5a1-0688ada2ba09)


In the original, the two lines under # provides udp syslog reception and Provides TCp syslog reception are commented out with. All you have to do is uncomment them and then restart the rsyslog service by running the command sudo systemctl restart rsyslog 


**Configuring rsyslog client on web01:**

To start this download rsyslog service onto web01 with the following command: _sudo yum install -y rsyslog_ 
Once this is installed create a file named sec350.conf inside the /etc/rsyslog.d directory path. Put this inside the file: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/7cd77473-b305-4b77-95d9-f7dab47ed4ec)


Once this is done restart rsyslog by running _sudo systemctl restart rsyslog_ and once this is done go to log01 and run the command _tail -f /var/log/messages _

Now go back to web01 and run the command _logger -t test TESTFROMWEB01TOLOG01_. This message should show up in the log01 common prompt. 


![image](https://github.com/antsap01/sec-350-01/assets/113813026/479a4ec8-b5b6-4443-a7fc-e59b4600735c)




