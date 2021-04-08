Configuration:
* LAN: 172.16.1.14
* Windows Server Management Machine

### Networking
* In the Network Adapter Settings, set the IP to reflect the static assigned IP for this machine. 

### Change the Hostname
* In Powershell: `rename-computer mgmt01-final`

### Join Domain
* Once the Domain Forest is configured on DC1, connect to the domain by going to System Information -> Change Workgroup or Domain, and logging into your domain with the DC1 admin credentials. 

### Adding Management Servers
* In Windows Server Manager, right-click on "All Servers" and add DC1 and DC2 to the Server List using their Ip Addresses. 

### Configuring Required Features
* Using Windows Server, Install the following features on MGMT1:
  * Remote Server Admin Tools
    * Role Admin Tools
      * AD DS and AD LDS Tools
      * DHCP Server Tools
      * DNS Server Tools
      * File Services Tools

### Test 1 
* 'hostname' to show what box we are testing on
* 'whoami' to show that we are logged in on our domain users
* 'nslookup' to show that the redundant AD infrastructure that we set up is working

### Expected Results for MGMT1
