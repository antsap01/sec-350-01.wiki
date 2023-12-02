
* ` set firewall name DMZ-to-LAN default-action 'drop'`

* `set firewall name DMZ-to-LAN rule 1 action 'accept'`

* `set firewall name DMZ-to-LAN rule 1 state established 'enable'`

* `set firewall name DMZ-to-LAN rule 10 action 'accept'`

* `set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communication with wazuh server'`

* `set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'`

* `set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'`

* `set firewall name DMZ-to-LAN rule 10 protocol 'tcp'`

* `set firewall name DMZ-to-LAN rule 20 action 'accept'`

* `set firewall name DMZ-to-LAN rule 20 description 'RDP to mgmt02'`

* `set firewall name DMZ-to-LAN rule 20 destination address '172.16.200.11'`

* `set firewall name DMZ-to-LAN rule 20 destination port '3389'`

* `set firewall name DMZ-to-LAN rule 20 protocol 'tcp'`

* `set firewall name DMZ-to-WAN default-action 'drop'`

* `set firewall name DMZ-to-WAN enable-default-log`

* `set firewall name DMZ-to-WAN rule 1 action 'accept'`

* `set firewall name DMZ-to-WAN rule 1 state established 'enable'`

* `set firewall name DMZ-to-WAN rule 10 action 'accept'`

* `set firewall name DMZ-to-WAN rule 10 destination address '172.16.50.0/29'`

* `set firewall name DMZ-to-WAN rule 10 destination port '123'`

* `set firewall name DMZ-to-WAN rule 10 protocol 'udp'`

* `set firewall name DMZ-to-WAN rule 999 action 'accept'`

* `set firewall name DMZ-to-WAN rule 999 source address '172.16.50.0/29'`

* `set firewall name LAN-to-DMZ default-action 'drop'`

* `set firewall name LAN-to-DMZ enable-default-log`

* `set firewall name LAN-to-DMZ rule 1 action 'accept'`

* `set firewall name LAN-to-DMZ rule 1 state established 'enable'`

* `set firewall name LAN-to-DMZ rule 10 action 'accept'`

* `set firewall name LAN-to-DMZ rule 10 description 'Allowing LAN connection to reach DMZ'`

* `set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.0/29'`

* `set firewall name LAN-to-DMZ rule 10 destination port '80,22'`

* `set firewall name LAN-to-DMZ rule 10 protocol 'tcp'`

* `set firewall name LAN-to-DMZ rule 10 source address '172.16.150.10'`

* `set firewall name LAN-to-DMZ rule 999 action 'accept'`

* `set firewall name LAN-to-DMZ rule 999 destination address '172.16.50.3'`

* `set firewall name LAN-to-WAN default-action 'drop'`

* `set firewall name LAN-to-WAN enable-default-log`

* `set firewall name LAN-to-WAN rule 1 action 'accept'`

* `set firewall name WAN-to-DMZ default-action 'drop'`
* `set firewall name WAN-to-DMZ enable-default-log`
* `set firewall name WAN-to-DMZ rule 1 action 'accept'`
* `set firewall name WAN-to-DMZ rule 1 state established 'enable'`
* `set firewall name WAN-to-DMZ rule 10 action 'accept'`
* `set firewall name WAN-to-DMZ rule 10 description 'allow HTTP from WAN to DMZ'`
* `set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'`
* `set firewall name WAN-to-DMZ rule 10 destination port '80'`
* `set firewall name WAN-to-DMZ rule 10 protocol 'tcp'`
* `set firewall name WAN-to-DMZ rule 20 action 'accept'`
* `set firewall name WAN-to-DMZ rule 20 description 'allow ssh from WAN to DMZ'`
* `set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'`
* `set firewall name WAN-to-DMZ rule 20 destination port '22'`
* `set firewall name WAN-to-DMZ rule 20 protocol 'tcp'`
* `set firewall name WAN-to-DMZ rule 20 source`
* `set firewall name WAN-to-DMZ rule 40 action 'accept'`
* `set firewall name WAN-to-DMZ rule 40 description 'wg0 to jump'`
* `set firewall name WAN-to-DMZ rule 40 destination address '172.16.50.4'`
* `set firewall name WAN-to-DMZ rule 40 destination port '51820'`
* `set firewall name WAN-to-DMZ rule 40 protocol 'udp'`
* `set firewall name WAN-to-LAN default-action 'drop'`
* `set firewall name WAN-to-LAN enable-default-log`
* `set firewall name WAN-to-LAN rule 1 action 'accept'`
* `set firewall name WAN-to-LAN rule 1 state established 'enable'`
* `set interfaces ethernet eth0 address '10.0.17.118/24'`
* `set interfaces ethernet eth0 description 'SEC350-WAN'`
* `set interfaces ethernet eth1 address '172.16.50.2/29'`
* `set interfaces ethernet eth1 description 'ANTHONY-DMZ'`
* `set interfaces ethernet eth2 address '172.16.150.2/24'`
* `set interfaces ethernet eth2 description 'ANTHONY-LAN'`
* `set nat destination rule 10 description 'HTTP->WEB01'`
* `set nat destination rule 10 destination port '80'`
* `set nat destination rule 10 inbound-interface 'eth0'`
* `set nat destination rule 10 protocol 'tcp'`
* `set nat destination rule 10 translation address '172.16.50.3'`
* `set nat destination rule 10 translation port '80'`
* `set nat destination rule 11 description 'SSH->JUMP'`
* `set nat destination rule 11 destination port '22'`
* `set nat destination rule 11 inbound-interface 'eth0'`
* `set nat destination rule 11 protocol 'tcp'`
* `set nat destination rule 11 translation address '172.16.50.4'`
* `set nat destination rule 11 translation port '22'`
* `set nat destination rule 40 description 'Wg0'`
* `set nat destination rule 40 destination port '51820'`
* `set nat destination rule 40 inbound-interface 'eth0'`
* `set nat destination rule 40 protocol 'udp'`
* `set nat destination rule 40 translation address '172.16.50.4'`
* `set nat destination rule 40 translation port '51820'`
* `set nat source rule 10 description 'NAT FROM DMZ to WAN'`
* `set nat source rule 10 outbound-interface 'eth0'`
* `set nat source rule 10 source address '172.16.50.0/29'`
* `set nat source rule 10 translation address 'masquerade'`
* `set nat source rule 20 description 'NAT LAN to WAN'`
* `set nat source rule 20 outbound-interface 'eth0'`
* `set nat source rule 20 source address '172.16.150.0/24'`
* `set nat source rule 20 translation address 'masquerade'`
* `set nat source rule 30 description 'NAT FROM MGMT to WAN'`
* `set nat source rule 30 outbound-interface 'eth0'`
* `set nat source rule 30 source address '172.16.200.0/28'`
* `set nat source rule 30 translation address 'masquerade'`
* `set protocols rip interface eth2`
* `set protocols rip network '172.16.50.0/29'`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set service dns forwarding allow-from '172.16.50.0/29'`
* `set service dns forwarding allow-from '172.16.150.0/24'`
* `set service dns forwarding allow-from '172.16.200.0/28'`
* `set service dns forwarding listen-address '172.16.150.2'`
* `set service dns forwarding listen-address '172.16.50.2'`
* `set service dns forwarding listen-address '172.16.150.10'`
* `set service dns forwarding listen-address '172.16.200.2'`
* `set service dns forwarding listen-address '172.16.200.13'`
* `set service dns forwarding system`
* `set service ssh listen-address '172.16.150.2'`
* `set service ssh listen-address '10.0.17.118'`
* `set system console device ttyS0 speed '115200'`
* `set system host-name 'edge-anthony'`
* `set system login user vyos authentication encrypted-password '$YUTCBnIl7XuxPfv7$UQXsMiDLSJsDs9mPJ2PQ.9IjjMks5MrKu6IlQRJsS.VIvkYeQXFvupJVrZMTQFYjkbTkRshVAYECJS337kHAS/'`
* `set system login user vyos authentication plaintext-password ''`
* `set system name-server '10.0.17.2'`
* `set system ntp server time1.vyos.net`
* `set system ntp server time2.vyos.net`
* `set system ntp server time3.vyos.net`
* `set system syslog global facility all level 'info'`
* `set system syslog global facility protocols level 'debug'`
* `set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'`
* `set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'`
* `set zone-policy zone DMZ interface 'eth1'`
* `set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'`
* `set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'`
* `set zone-policy zone LAN interface 'eth2'`
* `set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'`
* `set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'`
* `set zone-policy zone WAN interface 'eth0'`




