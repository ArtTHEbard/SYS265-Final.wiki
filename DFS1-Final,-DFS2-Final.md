Configuration: 
* LAN IP: 172.16.1.51, 52
* Windows Server Core
### Changing Hostname
* In Powershell: `rename-computer dfs1-final`, `rename-computer dfs2-final`
### Network Configuration
* Using Sconfig, set the Hostname, Static IP address, and Gateway.
* Restart the machine to apply these changes.
### Install SSH
* `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
* `Start-Service sshd`
* `Set-Service -Name sshd -StartupType 'Automatic'`
### Joining Domain
* Powershell: `Add-Computer -DomainName final-Restart`
### Set Powershell as main Shell for Ansible
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

`New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`
### Create DFS File Shares
> Install the "File Server" and "DFS Replication" Windows Server Role. 
* In the Computer Management window, under the Shared Folders menu, select the Shares folder to create new shares. 
### Create Network Shares
* Using Computer Management, under Shared Folders, create a new network share on both machines for user desktops. 
### Create Namespace
* In the DFS Manager, Create a new namespace, using the controller box as the Namespace server. 
* Configure permissions how you need in your environment. 
* Once the Namespace is created, create a new folder. 
* Choose your target remote folders for Replication
* You will be prompted to create a replication group.  Choose a primary member to be the base for the replication.
* Choose full mesh for topography.