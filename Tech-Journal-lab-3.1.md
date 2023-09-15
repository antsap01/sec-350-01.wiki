## **Configure wks01** **(host name and IP address)**

Changing the host name of wks01

to do this go into files and right click on "This PC" and select properties. 

Next go select change settings 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/aa16ea3d-e436-42f2-a3f9-3e78d179d3d0)

select change... and then change the host name to wks01-anthony

![image](https://github.com/antsap01/sec-350-01/assets/113813026/a221ce73-1ad5-4af1-88db-80cce62e93be)

To set up the network configurations go left click on the network icon on the bottom left of the screen then select ethernet > Change adapter options 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/5ea16584-5e67-42ac-82db-6c1a8361da06)

Once this is done double click on the interface and click on properties then double click on IPv4. make the following chnages: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/8ab120b3-1626-442d-affd-9ef6b0a9dd78)

you should have internet connection now 

 ## **Creating a new user on windows**


To do this go into the search bar and type _lusrmgr.msc_ 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/95c41038-9159-4a1b-8a50-1d1d8ad7c66d)

go into this application and right click on users and select new user... 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/ebd29011-a402-4ccc-8229-3252cbebc175)

Create a new user: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/80f54487-9555-4e5a-8a7d-3216028da350)

to add this user into a group right click on your new user and click properties then go to member of then select add

![image](https://github.com/antsap01/sec-350-01/assets/113813026/6bcf6d24-6700-417f-b202-928be56cb142)

type this into the prompt: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e6e1d82f-0711-4dab-ab21-45266bf1de2d)

select ok and then apply. logout and log into to your new account to change these configurations. 

## **Setting up MGMT02** 

Go into server manager and select local servers, after this click on Computer name to change the hostname 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e570b4a7-e627-4925-8bae-214aab1b88db)

After this, your computer will restart and now you can set up network configurations on mgmt02. To do this go back to the server manager go into the local server and click on Assigned by DHCP in the ethernet0 tab. Then go into ipv4 properties and make the following changes. 


![image](https://github.com/antsap01/sec-350-01/assets/113813026/89a5bd57-905f-4798-95f1-2548b82a608c)

once this is done you should get internet connection

go back to fw01 and create a rule similar to the DMZ to WAN rule for mgmt so that mgmt can reach the WAN. (address to use 172.16.200.0/28)

**making a new administrative user and password change on mgmt02**

Make a user the same way as in the wks01 user and add your new user to the administrator group 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/826f0d9e-a6b0-4204-9c5d-f8dd94abcd6d)

## **Setting up RIP on fw01 and fw-mgmt**

To do this start by running these commands on fw01 (config,commit,save)

_set protocols rip interface eth2_

_set protocols rip network 172.16.50.0/29_

next do something similar on fw-mgmt

_set protocols rip interface eth0_

_set protocols rip network '172.16.200.0/28'_

once this is done you should be able to ping on mgmt02

## **setting up wazuh**

**Setting up hostname and making a newuser**

to make a new user run these commands 

_sudo adduser anthony_

_sudo usermod -aG sudo anthony_

This will create a new user that has sudo privileges 

to change host name run the command _sudo hostnamectl set-hostname wazuh-anthony_


next we have to configure the network on our wazuh box and we do this by going into the 00-installer-config.yaml file (located in /etc/netplan) and making the following changes:

![image](https://github.com/antsap01/sec-350-01/assets/113813026/a1537936-2afd-478e-b147-f7e55b5d0ede)

**## Removing old log configurations**

On fw01 run this command 

_delete system syslog host 172.16.50.5 facility authpriv level info_

on web01 run this command in side the /etc/rsyslog.d directory

_sudo rm sec350.conf_







