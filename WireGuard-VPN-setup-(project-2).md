## **Installing wireguard on Jump**

To start run these two commands:

_sudo apt update_ and _sudo apt install wireguard_

after this create the keys for wireguard

_wg genkey | sudo tee /etc/wireguard/private.key_

_sudo chmod go= /etc/wireguard/private.key_

Once this is done you have to create the public key. do this by running this command 

_sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key_

Once this is done you have to create the wireguard config file (wg0.conf) which will be located in the /etc/wireguard directory

Create a conf file that looks like this 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/691f2d59-e0b0-4a1e-aef9-d2ce1a445bd9)

Once this is done go to the /etc/sysctl.conf file and uncomment this line and save

![image](https://github.com/antsap01/sec-350-01/assets/113813026/2446032c-abec-430b-a985-3ae75b6a1512)

After this is done go back into the wg0.conf file and add this to the file 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/a4c25658-b3c5-4847-85b9-a6fa1d8310b5)

After this launch up wg0 and make sure it is working. If it is go into vyos and create some firewall rules 

The first rule (rule 40) create a NAT destination rule that looks like this

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e4ee698f-8748-40bb-9bda-39c2bdb6d6be)

after this create a firewall rule on the WAN-to-DMZ firewall that looks like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/53d3d5e6-0537-49fa-a546-98e5c8194390)

Once these firewall rule are in place on edge01 go onto traveler and download wireguard. Once installed create a empty tunnel. You should get a private and public key

![image](https://github.com/antsap01/sec-350-01/assets/113813026/289aaacc-5cb1-4b34-9932-da5f61edcee8)

Once this is created go back to the wireguard config file and create a new conf file labeled wg0-client





