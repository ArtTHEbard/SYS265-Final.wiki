Configuration:
* LAN: 172.16.1.10,11
* CentOS 7

### Networking
* edit /etc/sysconfig/network-scripts/'network adapter'
* To set to static:
  * Change BOOTPROTO to none
  * Add the following fields: IPADDR, PREFIX, GATEWAY, DNS1
