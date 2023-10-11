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

![image](https://github.com/antsap01/sec-350-01/assets/113813026/2ec10ebf-71da-4039-8634-747f7583e383)

run _netplan apply_ to apply these changes

next we have to assign a new hostname and to do that run this command: _sudo hostnamectl set-hostname jump-anthony_

Once this is done go into vyos and make changes to the firewall rules for the LAN-to-DMZ firewall. The changes should look like this:

![image](https://github.com/antsap01/sec-350-01/assets/113813026/19c1c99d-ac23-47ab-9a93-4afa797aded2)

after this we have to change the listening port on ssh and to do this run these commands: 

_delete service ssh listen-address 0.0.0.0_

_set service ssh listen-address 172.16.150.2_

the new rule should look like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/d0693a00-cdc4-44ac-bcde-89ba23df244f)

## **Creating a Passwordless user**

To start you have to create a RSA key pair and to do this run the command _ssh-keygen -t rsa -C "jump user login"_

don't use a passphrase for this case and you can check if this worked by seeing if any keys appeared in your .ssh directory 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/0a047a19-a2b9-4489-9e95-ed23e148e068)







