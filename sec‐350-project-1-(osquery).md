## **Installing osquery on web01**

To do this run these commands: 

_curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery_

_sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo_

_sudo yum-config-manager --enable osquery-s3-rpm-repo_

_sudo yum install osquery_

## **intergrating osquery with wazuh**


