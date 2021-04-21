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
> Using Windows Server to manage Server Cores, Install the **FILE SERVER** Role on the box. 
* In the Computer Management window, under the Shared Folders menu, select the Shares folder to create new shares. 
* Add the DFS Management Tool feature, the DFS Namespace and Replication to the Management machine. 