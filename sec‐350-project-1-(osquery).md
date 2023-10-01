## **Installing osquery on web01**

To do this run these commands: 

_curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery_

_sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo_

_sudo yum-config-manager --enable osquery-s3-rpm-repo_

_sudo yum install osquery_

Once this is installed make a config file named osquer.conf with the /etc/osquery direcotry. Make the config file look like this

`{`
    `"options": {`
        `"config_plugin": "filesystem",`
        `"logger_plugin": "filesystem",`
        `"utc": "true"`
    `},`

    `"schedule": {`
        `"system_info": {`
        `"query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",`
        `"interval": 3600`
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

once this config file is made run these two commands: 

_sudo systemctl enable osqueryd_

_sudo systemctl start osqueryd_

after this is done make sure to see if there is a config file called ossec.conf that contains a variable that looks like <wodle name="osquery"/>

you can check by running the commands _sudo cat /var/ossec/etc/ossec.conf |less_ the output should look like this

![image](https://github.com/antsap01/sec-350-01/assets/113813026/7856560d-10c4-4f53-85d7-1bb1cdbf1331)
