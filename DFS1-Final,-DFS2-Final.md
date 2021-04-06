Configuration: 
* LAN IP: 172.16.1.51, 52
* Windows Server Core
### Changing Hostname
* In Powershell: `rename-computer dfs1-final`, `rename-computer dfs2-final`
### Network Configuration
* Using Sconfig, set the Hostname, Static IP address, and Gateway.
* Restart the machine to apply these changes.
### Joining Domain
* Powershell: `Add-Computer -DomainName final-Restart`