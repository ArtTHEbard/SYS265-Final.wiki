## Test 1 
> To test if our Redundant AD infrastructure is working we ran the following commands in order 'hostname' to show what box we are testing on, 'whoami' to show that we are logged in on our domain users, and 'nslookup' to show that the redundant AD infrastructure that we set up is working
* Expected Result: W1, W2, and MGMT1 are able to function with one of our DNS servers down
![Can still access AD and DNS from a domain account with DC1 down](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test1-1.PNG)
![Can still access AD and DNS from a domain account with DC1 down](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test1-2.PNG)
![Can still access AD and DNS from a domain account with DC1 down](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test1-3.PNG)
## Test 2
> To test if our Redundant DHCP works as intended, W1 received an IP from DHCP1, then we turned DHCP1 off (proved by ping), ran the `ipconfig /release` and `ipconfig /renew` commands, and checked to see if DHCP2 was now listed as the DHCP server. 
* Expected Result: DHCP2 shown as new DHCP server
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test2.PNG)
## Test 3
> To test that ansible is running correctly we ran ansible ping commands to test if all nodes were successfully communicating with the ansible controller.
* Expected Result: Green Pong replies from all nodes.
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test3-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test3-2.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test3-3.PNG)
## Test 4
## Test 5
> In order to ensure the completeness of our Domain environment, we used the "Add Server" function on MGMT01 to list domain-bound machines on the network. 
* Expected Result: DC1, DC2, MGMT1, WS1, WS2, DFS1, DFS2, and Util appear on the Domain Devices list. 

![Test 5 Expected Results](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test5.PNG)
## Test 6
> In order to test that the sudoers file included the windows AD group, we created a linux-admin group and tested elevating to sudo. 
* Expected Result: Elevation to sudo by linux-admin domain user possible. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test6-2.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test6-1.PNG)

## Test 7
> In order to verify a deployed Docker application, we ran `docker-compose ps` to show active docker applications, and a tab overlay showing Gitea active on the web browser. 
* Expected Result: Running Gitea instance shows up in docker-compose ps

![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/docker-test.PNG)
## Test 8
> In order to test whether our RDP GPO went into effect, we attempted to RDP between the two workstations. 
* Expected Results: RDP functions between WS1 and WS2. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test8-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test8-2.PNG)
## Test 9
> In order to test our wallpaper GPO, I used rsop.msc to ensure that the GPO was deployed, and observed to see whether or not the wallpaper deployed. 
* Expected Result: Wallpaper GPO is enforced, and the Wallpaper is applied. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test9-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test9-2.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test9-3.PNG)
## Test 10
> In order to test our DFS Group Policy, we verified that the DFS Namespace and Share were created, that the data existed on DFS1, and that it was replicated to DFS2. 
* Expected Result: DFS GPO is enforced, and user profiles exist on DFS1 and DFS2. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test10.PNG)
## Test 11
> To test the effectiveness of Ansible in installing Apt packages, we referenced the Ansible command output, and verified that the package (telnet) had been installed on Docker.
* Expected result: No error in Ansible output and Telnet exists on Docker-Final.
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test11-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test11-2.PNG)
## Test 12
> To test the effectiveness of Ansible in installing Yum packages, we referenced the Ansible command output, and verified that the package (telnet) had been installed on Util. 
* Expected result: No error in Ansible output and Telnet exists on Util-Final. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test12-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test12-2.PNG)
## Test 13
## Test 14
