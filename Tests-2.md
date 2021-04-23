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
# Test 14