## **Installing osquery on web01**

To do this run these commands: 

_curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery_

_sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo_

_sudo yum-config-manager --enable osquery-s3-rpm-repo_

_sudo yum install osquery_

## **intergrating osquery with wazuh**

Once this is installed we have to configure the WAZUH gui and web01 so that osquery is intergrated with wazuh. 

To start go into the groups setting inside wazuh and select the linux group. Once inside here click on files in the top right and edit the agent.conf file

make these changes to this file

![image](https://github.com/antsap01/sec-350-01/assets/113813026/7661ab5c-693c-40b7-ad3e-a9963c1c2142)

this wodle file will connect wazuh to the osquery folder.

after this go back into web01 and go inside the /etc/osquery and make a config file called osquery.conf

`  },`

    `"schedule": {`
        `"system_info": {`
        `"query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",`
        `"interval": 3600`
        `},`
        `"root_login": {`
        `"query": "SELECT * FROM las WHERE username = 'root' AND time > (( SELECT unix_time FROM time ) -3600);",`
        `"interval": 1,`
        `"description": "Login with ROOT Login."`
        `},`
        `"high_load_average": {`
        `"query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",`
        `"interval": 900,`
        `"description": "Report if load charge is over 70 percent."`
        `},`
        `"low_free_memory": {`
        `"query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",`
        `"interval": 1800,`
        `"description": "Free RAM is under 10%."`
        `}`
    `},`

    `"packs": {`
        `"osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",`
        `"incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",`
        `"it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",`
        `"vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",`
        `"hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",`
        `"ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"`
    `}`
`}`

once this is done go back to the wazuh gui and save the agent.conf to save these configurations. 

run _systemctl enable osqueryd_ and _systemctl start osqueryd_ to start the osquery service. To check if its up an running run _systemctl status osqueryd_

![image](https://github.com/antsap01/sec-350-01/assets/113813026/2ab7132c-1af3-4476-8f18-77f8ef5155a1)

once this is done you should be able to see osquery messages appear in the wazuh security module 

