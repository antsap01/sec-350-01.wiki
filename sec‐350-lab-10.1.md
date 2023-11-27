## **Setting up AD on mgmt02**

On mgmt02 go into server manager and click manage > Add Roles and Features > and then click Active Directory Domain Services 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/840e2629-9fd4-4e34-8a43-2679a5bd01ad)

once this is installed go to the flag on top of the screen and click promote to a domain user. After this run through the following prompts to promote to a domain user 

After this is done create a new domain user. Do this by going to Active Directory Users and Computers and go to your domain that you created and right click on it. Go down to new and click on "user" 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/36c97d0b-87fd-4d51-8b10-e5247f3e7f70)


once you created a new user, right click on it and select add to a group. Add your user to the Domain Admins group 

## **setting up firewall rules on fw-mgmt**

On fw-mgmt you have to great two groups which will be named PORT-TCP and PORT-UDP. To create these groups run these series of commands 

set firewall group port-group PORT-TCP port 135

set firewall group port-group PORT-TCP port 464

set firewall group port-group PORT-TCP port 49152-65535

set firewall group port-group PORT-TCP port 389

set firewall group port-group PORT-TCP port 636

set firewall group port-group PORT-TCP port 3268

set firewall group port-group PORT-TCP port 3269

set firewall group port-group PORT-TCP port 53

set firewall group port-group PORT-TCP port 88

set firewall group port-group PORT-TCP port 445

set firewall group port-group PORT-UDP port 123

set firewall group port-group PORT-UDP port 464

set firewall group port-group PORT-UDP port 389

set firewall group port-group PORT-UDP port 53

set firewall group port-group PORT-UDP port 88

Once these are made create two firewall rules that look like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e5c169dd-c32c-456d-8f22-42bcd6453413)

![image](https://github.com/antsap01/sec-350-01/assets/113813026/c0bb1c1c-a320-4800-9514-cee08e063f26)

Once this is made go onto wks01 on join it to the domain that was created on mgmt02 

## **Joining wks01 to the domain**

before you join wks01 to the domain make sure you change the DNS settings to point to 172.16.200.11 rather than the LAN interface (172.16.150.2) 

After this is done on wks01, go to files and right click on "This PC" and select properties and then go to Change Settings. 

Click domain and type in the name of the domain name that was created on mgmt02. 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/3b4e70d9-c49e-4e05-b035-dda3adac8cee)

Click OK and type in your domain user credentials. 

## **Installing Wazuh on mgmt02 and wks01**

Before we install go create a windows group so that you can keep the windows boxes separate from the other boxes that are already on wazuh

Like before with Linux go create a new agent for windows and once this is done you should get a command that looks like this 

`Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows' `

Run this into powershell and run the command (on an elevated shell) _NET START Wazuh_

After this is done we need to install this onto mgmt02. 

What I did to do this was I first installed WinScp and moved the Wazuh install command onto mgmt01. Once this was done I ssh into mgmt01 from mgmt02 and cat the wazuh install command file. After I was able to copy and paste the wazuh install command into a new text file onto mgmt02 which then I was able to install and run wazuh the same way I did on windows
