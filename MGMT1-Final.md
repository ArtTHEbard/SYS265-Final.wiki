Configuration:
* LAN: 172.16.1.14
* Windows Server Management Machine

### Networking
* In the Network Adapter Settings, set the IP to reflect the static assigned IP for this machine. 

### Change the Hostname
* In Powershell: `rename-computer mgmt01-final`
### Set Powershell as main Shell for Ansible
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

`New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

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
  * DFS Management Tools
  * DFS Namespaces
  * DFS Replication
  * GPO Manager
