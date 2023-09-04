**Changing rsyslog file on rw01 to show timezone and date **

First go inside the file rsyslog.conf file located in the etc directory and comment out the following line: 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/e2dd9e8f-5075-461d-91a4-66e3aa1d0397)


After this restart rsyslog by running the following command: __sudo systemctl restart rsyslog __


Once this is done you can test it by running the command _logger -t test whattimeisit_ then run _sudo cat /var/log/syslog | grep whattimeisit_ and this will pop up 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/b899293c-68ff-4c70-9b80-709dcdf65826)


**Changing rsyslog file on web01 to show timezone and date **

To do this go into the rsyslog.conf file and comment out the following line 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/aca1e5d3-1f42-4ab7-bba5-3a4ac6c0e8cf)


Once this is done restart rsyslog by running the following command: _sudo systemctl restart rsyslog_

**Changing rsyslog file on log01 to show timezone and date **

To do this go into the rsyslog.conf file and comment out the following line 

![image](https://github.com/antsap01/sec-350-01/assets/113813026/f8d09859-ab27-40a7-964b-881affe34cdb)

Once this is done restart rsyslog the same way as in web01 


