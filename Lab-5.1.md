## **Adding mod_security to web01**

To start this we need to add a rule to the WAN-to-DMZ firewall that allows established connections to return to DMZ. To do this make a rule 1 in the WAN-to-DMZ firewall that looks like this: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/fdd5c825-759c-42ea-8b2c-5a6ecfb43648)

next we have to create a temp rule for the DMZ-to-WAN firewall that allows connection to be made from DMZ to the WAN interface. Do this by making a firewall rule named 999: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/7a287b79-11a0-4423-85cf-d366b2704ffb)

once these rules are created run this command on web01: 

_sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y_

this will install mod_security as well as PHP 

restart httpd after this is downloaded with _systemctl_

after this delete this rule so it isn't active anymore: do this by running this command: 

_delete firewall name DMZ-to-WAN rule 999_

## **adding a PHP file on web01**

go into the directory /var/www/html and create a file called index.php and create a file that looks like this 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/2a4aec95-c2d7-4943-84ba-873a376a8d04)

once this is done you should be able to execute commands in a web browser. for example: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/9a633e77-50b4-4b58-a66f-68d0fedb2748)










