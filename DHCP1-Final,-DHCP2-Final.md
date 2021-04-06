Configuration:
* LAN: 172.16.1.10,11
* CentOS 7

### Networking
* edit /etc/sysconfig/network-scripts/'network adapter'
* To set to static:
  * Change BOOTPROTO to static
  * Add the following fields: IPADDR, PREFIX, GATEWAY, DNS1, DNS2 to match your network environment. 
* Restart the network: `systemctl restart network`
### Changing Hostname
* Change the hostname by using `hostnamectl set-hostname dhcp1-final`, `hostnamectl set-hostname dhcp2-final`
