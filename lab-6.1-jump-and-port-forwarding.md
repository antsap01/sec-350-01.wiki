## **Prep for jump setup**

To start remove the static route that goes to DMZ on rw01. To do this run the command _sudo nm-connection-editor_ and click on "wired connection 1" once this is done go into IPv4 settings > routes > delete. This will delete the route. To save restart the network (you can do this by disconnecting and reconnecting to the network). 

Next setup a Port forwarding rule on fw01 that looks like this. 

(run these commands to make this rule) 

_set nat destination rule 10 description HTTP->WEB01_

_set nat destination rule 10 destination port 80_

_set nat destination rule 10 inbound-interface eth0_

_set nat destination rule protocol tcp_

_set nat destination rule 10 translation address 172.16.50.3_

_set nat destination rule 10 translation port 80_

![image](https://github.com/antsap01/sec-350-01/assets/113813026/168887d4-7a26-4069-a97a-c5278ffb28d4)

## **setting up jump01**

wire the box to the DMZ network, IP address 172.16.50.4/29, hostname jump-anthony

To change the IP address of jump01 go into the 00-installer-config.yaml file that is located in the /etc/netplan directory path and make the following changes. 

