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
### Configuring GPOs
> User Profile GPOs
* In AD/DS, create a new OU for the affected users. 
* In the GPO Manager, Create a New GPO called User Profiles under the OU you created. 
  * Navigate to the Folder Redirection Rule under User Config > Policies > Windows Settings > Folder Redirection. 
  * Configure the GPO rule to redirect the User Profile Folders to the DFS share creates on DFS1 (see DFS1 page for guide). 
  * Save, Right-click on the GPo, and select "Enforce"
  * On each workstation, run the command `gpupdate /force` to enforce the GPO
  * You should now see the user profiles populating on DFS1 and DFS2 and syncing across the two Workstations. 
> Wallpaper GPO
* In AD/DS, create a new OU for the affected workstations. 
* In the GPO Manager, Create a New GPO called Wallpaper under the OU you created. 
  * Navigate to the Desktop Wallpaper rule under User Config > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper. 
  * Choose an image for the wallpaper, and host it on DFS1. 
  * Right click, then select edit.  Select Enabled from the new Window, and in the Wallpaper Name field, list the path to the image you wish to use. 
  * Save, Right-click on the GPo, and select "Enforce"
  * On each workstation, run the command `gpupdate /force` to enforce the GPO
  * The wallpaper should now be reflected across the machines in your OU. 
> RDP GPO
* In the GPO Manager, Create a New GPO called RDP under the OU you created.
  * Use the RDP rule under Computer Configuration >> Administrative Templates >> Windows Components >> Remote Desktop Services >> Remote Desktop Session Host >> Connections and select Allow Users to connect remotely using Remote Desktop Services. 
  * Select Enable. Apply and Save. 
  * In the GPO OU menu, select the RDP GPO and select Enforce. 