Configuration:
* LAN IP: 172.16.1.15
* CentOS 7
### Add new Sudo User
* Use the following commands to add a new sudo user:
  * useradd username
  * passwd username
  * usermod -aG wheel username
### Networking
* edit /etc/sysconfig/network-scripts/'network adapter'
* To set to static:
  * Change BOOTPROTO to static
  * Add the following fields: IPADDR, PREFIX, GATEWAY, DNS1, DNS2 to match your network environment. 
  * Example: [Util Network File](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Util/util-network)
* Restart the network: `systemctl restart network`
### Changing Hostname
* Change the hostname by using `hostnamectl set-hostname util-final`
### Add domain
* `yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`
* Update /etc/hosts and /etc/resolv.conf to add AD/DNS servers. 
  * /etc/hosts: IP ADDRESS   AD SERVERNAME  adserver
  * /etc/resolv.conf: servername IPADDRESS
* Join domain using realmd
  * `realm join --user=tech adserver.example.com`
### Adding a AD Group to Sudoers
* In the `/etc/sudoers` file, add the following lines:
  * `final\\linux-admin     ALL=(ALL) ALL`
  * Save the file and exit. 
  * You should now be able to log in as "final\user" and elevate to sudo. 
### Deployer User
* Create a deployer user to control Ansible and the nodes.
* `adduser deployer`
* Edit the /etc/sudoers file and add: `deployer ALL=(ALL) NOPASSWD: ALL`