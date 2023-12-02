## **zeek setup**

To start change the host name to zeek-yourname, create a new admin user, and edit the 00-installed-config.yaml file to look like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/d3560939-1497-4c50-a87d-bfafe710b2c5)

on the edge firewall make a temporary rule in the DMZ-to-WAN firewall to allow zeek to ping outside of the network. Make a rule 999 that looks like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e50ea135-4c73-4ae8-ae9a-2fb78d614f42)

After this is done make one other change to the edge firewall. this change is creating a firewall on the DMZ-to-WAN firewall to allow port 123 UDP for all DMZ interfaces.

The firewall rule will look like this. 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/47fa3493-0722-439a-88af-859cbc6cf1be)

Once these are set, install ntp using the command _apt install -y ntp_

start and enable ntp and make sure it is active. 

Once this is done, go onto zeek and run these commands to install zeek: 

_echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list_

_curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null_

_sudo apt update_

_sudo apt install zeek-6.0_

after this is done and running, go into the /opt/zeek/etc/node.cfg file and make the following changes to the file: (note, copy the original config and rename it to node.orig) 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/ca276226-392a-46da-8ac3-07a9306a1fd2)


Go into the /opt/zeek/share/zeek/sites and make a change to the local.zeek file. Add the following line: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/0b3529cc-406c-4927-bd6a-1bfdd7ac160b)

Next go into the /opt/zeek/etc and change the LogRotationInterval time to 86400 in the zeekctl.cfg

![image](https://github.com/antsap01/sec-350-01/assets/113813026/b3cf199e-94af-4843-99e3-d8cafc65f263)

After this is done elevate your user to root and make a change to the /root/.profile file. Add this line: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/73cae203-6097-4f54-8314-792836c75afb)

after this you can check if this line is in the new root directory run these series of commands: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/33a42ae1-29ee-4232-b030-461068a001f5)


Updated Firewall configs: 

https://github.com/antsap01/sec-350-01/wiki/edge01-firewall-configs
