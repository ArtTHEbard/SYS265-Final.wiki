Configuration:
* LAN 172.16.1.12, 13
* Windows Server Core

### Networking
* Using Sconfig, set the Hostname, Static IP address, and Gateway.
* Restart the machine to apply these changes.
### Install SSH
* `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
* `Start-Service sshd`
* `Set-Service -Name sshd -StartupType 'Automatic'`


### Installing AD Remote Controls
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName final.local`
* Restart the Machine

### Allow Remote Management
* `Set-NetFirewallRule -DisplayGroup "Remote Event Log management" -Enabled True`

### Installing ADDS
* The [configuration](https://thesolving.com/server-room/how-to-add-a-backup-domain-controller-to-an-existing-active-directory-domain/) that we followed to make the Redundant ADDS
* Install Active Directory Domain Services under the Server Roles section of Roles and Features
* Make sure the primary DNS server changes were pushed through

### Deployment Configuration
* Directory Services Restore Mode (DSRM) Password: P@$$Word
* Under Additional Options make sure to replicate from your primary DNS server
### Set Powershell as main Shell for Ansible
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

`New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`