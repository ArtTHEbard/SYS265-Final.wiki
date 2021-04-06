Configuration: 
* LAN IP: 172.16.1.51, 52
* Windows Server Core
### Changing Hostname
* In Powershell: `rename-computer dfs1-final`, `rename-computer dfs2-final`
### Network Configuration
* Navigate to the Network Adapter Settings
* Set IP configuration to the assigned static IP
* Ensure that DNS servers are set to DC1 and DC2
### Joining Domain
* Once the Domain Forest is configured on DC1, connect to the domain by going to System Information -> Change Workgroup or Domain, and logging into your domain with the DC1 admin credentials.