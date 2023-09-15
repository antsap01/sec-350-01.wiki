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









