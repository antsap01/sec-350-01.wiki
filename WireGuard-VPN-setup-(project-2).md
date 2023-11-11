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

![image](https://github.com/antsap01/sec-350-01/assets/113813026/1df447a2-464b-4fc6-8907-1043c0710070)


Once this is done go to the /etc/sysctl.conf file and uncomment this line and save

![image](https://github.com/antsap01/sec-350-01/assets/113813026/2446032c-abec-430b-a985-3ae75b6a1512)


After this launch up wg0 and make sure it is working. If it is go into vyos and create some firewall rules 

The first rule (rule 40) create a NAT destination rule that looks like this

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e4ee698f-8748-40bb-9bda-39c2bdb6d6be)

after this create a firewall rule on the WAN-to-DMZ firewall that looks like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/53d3d5e6-0537-49fa-a546-98e5c8194390)

Once these firewall rule are in place on edge01 go onto traveler and download wireguard. Once installed create a empty tunnel. You should get a private and public key

![image](https://github.com/antsap01/sec-350-01/assets/113813026/289aaacc-5cb1-4b34-9932-da5f61edcee8)

Once this is created go back to the wireguard config file and create a new conf file labeled wg0-client

Add these contents into the new client file that has been created on traveler 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/8d52d602-57e8-4f3a-93f6-f2427789e8c6)

the public key used in this file is the one that was created on jump. This will allow the VPN to tunnel into jump so it can reach mgmt02 

After this is done go back into the wg0.conf file that was created on jump and add these following lines

![image](https://github.com/antsap01/sec-350-01/assets/113813026/a48ebda3-58b8-4b7d-a639-32a220ed14d9)

This public key is the one that was created on traveler. Should find on the top of the client config file 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/a598fd9f-298c-49e3-9666-bb224bbfb811)

After this is done activate the connection on traveler. 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/57cdaecc-97b0-478d-b20e-0ff71efefd64)

if this works you should be able to RDP into mgmt02 on traveler using the MGMT02 IP address (172.16.200.11) 


References: 

https://serverfault.com/questions/1075973/wireguard-how-to-only-tunnel-some-of-the-traffic

https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04

https://serversideup.net/how-to-configure-a-wireguard-windows-10-vpn-client/





