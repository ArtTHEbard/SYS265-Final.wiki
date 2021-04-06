Configuration:
* LAN: 172.16.1.10,11
* CentOS 7

### Networking
* In order to set a static IP address in Ubuntu, edit the /elc/netplan/CONFIGFILENAME.yaml
* Add lines to the file to look like this:

Reference this [file.](https://github.com/ArtTHEbard/SYS265/blob/main/Ubuntu/networkconfig)

* After this file is configured, use the command `netplan apply`
