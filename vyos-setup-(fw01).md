Fw01 setup: 

**Setting up hostname: **

To do this we need to run the following commands in this order

Configure 
Set system host-name fw1-anthony 
Commit
Save 
exit (run this command until you see the login prompt again) 

If this works you can run the command _hostname_ to see the hostname of the system. This should be the output

![image](https://github.com/antsap01/sec-350-01/assets/113813026/2a6fc5e2-b2e8-4377-82b5-f287fa2f16b8)


**Setting up Interface descriptions:**

First check if there is any previous configuration on the system. Do this by running _show interfaces_.  

Afterwards we have to add descriptions to the following interfaces so that we can identify which IP goes to what. This can be done by running the following commands:
_Configure _
_set interfaces ethernet eth0 description SEC350-WAN_
_commit_
_save_
_exit_

Do the same for DMZ and LAN (name them anthony-DMZ and anthony-LAN. Once this is done run _show interfaces_ and this should be the output

![image](https://github.com/antsap01/sec-350-01/assets/113813026/26a781c6-527a-4b2d-b3c7-5f639ec8c057)


**Setting up IP addresses: **
To do this run these commands

_Configure_
_set interfaces ethernet eth0 address 10.0.17.118/24 (do the following for DMZ and LAN as well) _
_Commit_
_Save _
_Exit _

To check if this worked run the _show interfaces_ command. Output should look like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e6e0d320-be22-4be7-bae0-7ea36e933d75)


Now that this is done. We have to set up the Default gateway and the DNS server. (remember to configure before and commit and save after these configurations changes) 

To start this run the command _set protocols static route 0.0.0.0/0 next-hop 10.0.17.2_ (this is the default gateway) 

Next run _set system name-server 10.0.17.2 _(this sets up the dns server) 

Commit and save after running these two commands. Then exit afterwards
