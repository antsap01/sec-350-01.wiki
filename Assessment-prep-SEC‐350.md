
[firewall configs](https://github.com/antsap01/sec-350-01/wiki/fw01-and-fw%E2%80%90mgmt-configs) 

## Nginx setup (ubuntu)

First step is running the commands: 

_sudo apt update_ and _sudo apt install nginx_

once this is installed we need to allow it in the UFW firewall. To do this run these commands

_sudo ufw app list_

_sudo ufw allow 'Nginx HTTP'_

_sudo ufw enable_ and to check if this worked run the command _sudo ufw status_

![image](https://github.com/antsap01/sec-350-01/assets/113813026/c3acf45f-5c42-483e-8c6a-2073ff37af2f)

## **Creating key pair on windows to use a passwordless login**

![image](https://github.com/antsap01/sec-350-01/assets/113813026/b1079ae0-d515-4dac-9928-f3680d2d6751)

![image](https://github.com/antsap01/sec-350-01/assets/113813026/89372586-0116-490d-a7f9-3e619d304416)

once this is done run these commands: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/ec8fff95-81d2-4b13-9f84-8cedd0c7448d)


## **DHCP setup**

https://www.howtoforge.com/how-to-install-and-configure-dhcp-server-on-ubuntu-20-04/ 
