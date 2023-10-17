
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





