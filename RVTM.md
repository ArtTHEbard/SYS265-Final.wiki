| Requirement| Description | Test |
|------------|-------------|------|
|1| Redundant AD infrastructure using [DC1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final) + [DC2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final). One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.|[1](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-1) |
|2| [DHCP1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DHCP1-Final,-DHCP2-Final) and [DHCP2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DHCP1-Final,-DHCP2-Final) should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.|[2](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-2) |
|3| [[MGMT2-Final]] will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |[3](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-3)|
|4| [[Util-Final]] will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook | |
|5| [[MGMT1-Final]], [DC1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final), [DC2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DC1-Final,-DC2-Final), [DFS1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DFS1-Final,-DFS2-Final), [DFS2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/DFS1-Final,-DFS2-Final) and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. |[5](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-5) |
|6| Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). |[6](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-6) |
|7| Install docker and a wiki/application of your choice on [[Docker-Final]]. (NOT WORDPRESS!) |[7](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-7)|
|8| Create a Domain Group Policy that allows [W1-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/W1-Final,-W2-Final)+ [W2-Final](https://github.com/ArtTHEbard/SYS265-Final/wiki/W1-Final,-W2-Final) to remote desktop between one another. | |
|9| Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | |
|10| Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. ||
|11| Use Ansible to install an apt-package |[11](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-11)|
|12| Use Ansible to install a yum package. |[12](https://github.com/ArtTHEbard/SYS265-Final/wiki/Tests#test-12)|
|13| Use Ansible to add a new Linux local user can be an SSH user or one with a password. ||
|14| Use Ansible to add a new Windows domain user. ||

