Configuration:
* LAN: DHCP IP .100-150
* Windows 10

### Changing Hostname
* In Powershell: `rename-computer ws1-final`, `rename-computer ws2-final`
### Network Configuration
* Set IP configuration to DHCP
* Ensure that DNS servers are set to DC1 and DC2
### Joining Domain
* Once the Domain Forest is configured on DC1, connect to the domain by going to System Information -> Change Workgroup or Domain, and logging into your domain with the DC1 admin credentials.

### Test 1 
* 'hostname' to show what box we are testing on
* 'whoami' to show that we are logged in on our domain users
* 'nslookup' to show that the redundant AD infrastructure that we set up is working

### Expected Results for W1


### Expected Results for W2

