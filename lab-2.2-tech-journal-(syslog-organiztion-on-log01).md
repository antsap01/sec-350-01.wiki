**Mgmt01 setup **

**Creating a new sudo user account: **
 
To start run the command _sudo addnewuser anthony_ and go through the prompts 


![image](https://github.com/antsap01/sec-350-01/assets/113813026/f70435ea-ce47-4240-8380-cc32990244fa)



Second add that new user to the sudo group by running the command _sudo usermod -aG sudo anthony_. To test this logout of champuser and log back into the new account and elevate it to a sudo using _sudo -i_

![image](https://github.com/antsap01/sec-350-01/assets/113813026/c2e774ec-4164-431f-845f-38f7befc2434)


**Setting hostname: **

_Run the command sudo hostnamectl set-hostname mgmt01-anthony_

**Configuring the network**
Go inside the the /etc/netplan/01-network-manager-all.yaml file and make the following changes: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/508d0b68-152a-49fa-9f70-2e3f7a19d937)


Then run _sudo netplan_ apply to apply these changes

**Setting up vyos for mgmt01 **

To do this we are going to have to create a NAT rule that allows LAN to access a WAN interface. (Did a similar thing to DMZ when configuring log01 and web01). 

To start this run these commands: 


_Set nat source rule 10 outbound-interface eth0_
_Set nat source rule 10 source address 172.16.150.0/24_
_Set nat source rule 10 translation address masquerade_

After this we have to set up the firewall for DNS forwarding on mgmt01. To do this run these commands: 

_Set service dns forwarding listen-address 172.16.150.2_

_Set service dns forwarding allow-from 172.16.150.0/24_

_Set service dns forwarding system _

Once this is done you should be able to ping hosts by their DNS name on mgmt01


**Configuring ssh-key authentication  login on mgmt01 to log01 **


Start this by running the command _ssh-keygen_ (don’t create a key pair with a password in this case) 

Next copy the public key that was created by running the command _ssh-copy-id anthony@172.16.50.5_ this will copy the public key onto log01. This should be your output: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/eb29b23c-f297-42e4-91d1-88fc5125d927)


To check if the right key was added go onto log01 and get into the .ssh directory and cat the authorized_keys file: the output should be the public key. Now you should be able to ssh without using a password 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/06c88ea1-64a8-43be-817d-64878444ae25)


**Log Organization: **

First step is to use the wget command to pull a custom rsyslog file onto log01. To do this run this command:  _wget http://10.0.17.3/03-sec350.conf_  (make sure you run this command inside the /etc/rsyslog.d directory) once this is done cat the conf file that was just pulled and this should be the output: 


![image](https://github.com/antsap01/sec-350-01/assets/113813026/25b6f7fd-e0e2-4859-bd0a-07eba98505ec)


**Logging Authorization events**
 
Change the sec350.conf file that was created on web01 so that authentication events are forwarded to the log server. Do this by making you config file look like this

![image](https://github.com/antsap01/sec-350-01/assets/113813026/056f356e-e4b3-40e8-bcf3-f0769657a02f)


Restart rsyslog service after this configuration change

**fw01: Logging Authorization Events**

To start this process go into vyos on run this command (remember to run configure, commit, save) _set system syslog host 172.16.50.5 facility authpriv level info _
This will send any authentication messages from the firewall to log01 

**Changing default password on vyos**

To start this restart the router and once you get to this screen press e or any key to interrupt the boot process: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/df1538f6-2d4a-44ed-8aa6-b4bad969620a)


Once here go lost password change KVM and hit enter. After a minute the bootup will ask you if you want to reset your password

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e32c2582-9d07-4626-af38-247fe4c9f204)


Next it will prompt you to select a user you want to change the password for and once that is done retype the new password and reboot the computer (your configs will stay the same) 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/1a5aeeca-4619-498e-982f-4a5b72e5be40)

