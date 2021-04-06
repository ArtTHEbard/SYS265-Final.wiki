Configuration: 
* LAN IP: 172.16.1.51, 52
* Windows Server Core
### Changing Hostname
* In Powershell: `rename-computer dfs1-final`, `rename-computer dfs2-final`
### Network Configuration
* Using Sconfig, set the Hostname, Static IP address, and Gateway.
* Restart the machine to apply these changes.
### Joining Domain
* Once the Domain Forest is configured on DC1, connect to the domain by going to System Information -> Change Workgroup or Domain, and logging into your domain with the DC1 admin credentials.