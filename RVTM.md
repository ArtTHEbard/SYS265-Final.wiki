| Requirement| Description | Test |
|------------|-------------|------|
|1| Redundant AD infrastructure using [DC1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final) + [DC2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final). One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.|[1](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-1) |
|2| [DHCP1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DHCP1-Final,-DHCP2-Final) and [DHCP2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DHCP1-Final,-DHCP2-Final) should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.|[2](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-2) |
|3| [[MGMT2-Final]] will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |[3](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-3)|
|4| [[Util-Final]] will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook |[4](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-4) |
|5| [[MGMT1-Final]], [DC1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final), [DC2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final), [DFS1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DFS1-Final,-DFS2-Final), [DFS2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DFS1-Final,-DFS2-Final) and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. |[5](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-5) |
|6| Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). |[6](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-6) |
|7| Install docker and a wiki/application of your choice on [[Docker-Final]]. (NOT WORDPRESS!) |[7](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-7)|
|8| Create a Domain Group Policy that allows [W1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/W1-Final,-W2-Final)+ [W2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/W1-Final,-W2-Final) to remote desktop between one another. |[8](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-8) |
|9| Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |[9](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-9) |
|10| Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. |[10](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-10)|
|11| Use Ansible to install an apt-package |[11](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-11)|
|12| Use Ansible to install a yum package. |[12](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-12)|
|13| Use Ansible to add a new Linux local user can be an SSH user or one with a password. |[13](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-13)|
|14| Use Ansible to add a new Windows domain user. |[14](https://github.com/ArtTHEbard/SYS265-Final/wiki/RVTM#test-14)|

# Test 1 
> To test if our Redundant AD infrastructure is working we ran the following commands in order 'hostname' to show what box we are testing on, 'whoami' to show that we are logged in on our domain users, and 'nslookup' to show that the redundant AD infrastructure that we set up is working
* Expected Result: W1, W2, and MGMT1 are able to function with one of our DNS servers down
![Can still access AD and DNS from a domain account with DC1 down](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test1-1.PNG)
![Can still access AD and DNS from a domain account with DC1 down](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test1-2.PNG)
![Can still access AD and DNS from a domain account with DC1 down](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test1-3.PNG)
# Test 2
> To test if our Redundant DHCP works as intended, W1 received an IP from DHCP1, then we turned DHCP1 off (proved by ping), ran the `ipconfig /release` and `ipconfig /renew` commands, and checked to see if DHCP2 was now listed as the DHCP server. 
* Expected Result: DHCP2 shown as new DHCP server
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test2.PNG)
# Test 3
> To test that ansible is running correctly we ran ansible ping commands to test if all nodes were successfully communicating with the ansible controller.
* Expected Result: Green Pong replies from all nodes.
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test3-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test3-2.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test3-3.PNG)
# Test 4
> To test whether the application (Vim) was deployed by Ansible, we ensured that Ansible ran without error, and that Vim existed on Util. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test4-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test4-2.PNG)
# Test 5
> In order to ensure the completeness of our Domain environment, we used the "Add Server" function on MGMT01 to list domain-bound machines on the network. 
* Expected Result: DC1, DC2, MGMT1, WS1, WS2, DFS1, DFS2, and Util appear on the Domain Devices list. 
![Test 5 Expected Results](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test5.PNG)
# Test 6
> In order to test that the sudoers file included the windows AD group, we created a linux-admin group and tested elevating to sudo. 
* Expected Result: Elevation to sudo by linux-admin domain user possible. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test6-2.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test6-1.PNG)
# Test 7
> In order to verify a deployed Docker application, we ran `docker-compose ps` to show active docker applications, and a tab overlay showing Gitea active on the web browser. 
* Expected Result: Running Gitea instance shows up in docker-compose ps
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/docker-test.PNG)
# Test 8
> In order to test whether our RDP GPO went into effect, we attempted to RDP between the two workstations. 
* Expected Results: RDP functions between WS1 and WS2. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test8-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test8-2.PNG)
# Test 9
> In order to test our wallpaper GPO, I used rsop.msc to ensure that the GPO was deployed, and observed to see whether or not the wallpaper deployed. 
* Expected Result: Wallpaper GPO is enforced, and the Wallpaper is applied. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test9-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test9-2.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test9-3.PNG)
# Test 10
> In order to test our DFS Group Policy, we verified that the DFS Namespace and Share were created, that the data existed on DFS1, and that it was replicated to DFS2. 
* Expected Result: DFS GPO is enforced, and user profiles exist on DFS1 and DFS2. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test10.PNG)
# Test 11
> To test the effectiveness of Ansible in installing Apt packages, we referenced the Ansible command output, and verified that the package (telnet) had been installed on Docker.
* Expected result: No error in Ansible output and Telnet exists on Docker-Final.
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test11-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test11-2.PNG)
# Test 12
> To test the effectiveness of Ansible in installing Yum packages, we referenced the Ansible command output, and verified that the package (telnet) had been installed on Util. 
* Expected result: No error in Ansible output and Telnet exists on Util-Final. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test12-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test12-2.PNG)
# Test 13
> To test if our playbook created a new domain user on Linux, we ensured that the playbook ran without error, and that the user was created. 
* Expected Results: No error in Ansible and user created.
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test13-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test%2013-2.PNG)
# Test 14
> To test if our playbook created a new domain user on Windows, we ensured that the playbook ran without error, and that the user was created. 
* Expected Results: No error in Ansible and user created. 
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/test14-1.PNG)
![](https://github.com/ArtTHEbard/SYS265-Final/blob/main/tests/test14-2%20.PNG)
