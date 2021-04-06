Configuration:
* LAN: 172.16.1.14
* Windows Server Management Machine

### Networking
* In the Network Adapter Settings, set the IP to reflect the static assigned IP for this machine. 

### Change the Hostname
* In Powershell: `rename-computer mgmt01-final`

### Adding Management Servers
* In Windows Server Manager, right-click on "All Servers" and add DC1 and DC2 to the Server List using their Ip Addresses. 