## **zeek setup**

To start change the host name to zeek-yourname, create a new admin user, and edit the 00-installed-config.yaml file to look like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/d3560939-1497-4c50-a87d-bfafe710b2c5)

on the edge firewall make a temporary rule in the DMZ-to-WAN firewall to allow zeek to ping outside of the network. Make a rule 999 that looks like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e50ea135-4c73-4ae8-ae9a-2fb78d614f42)

