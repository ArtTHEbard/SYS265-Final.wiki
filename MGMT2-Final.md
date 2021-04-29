Configuration: 
* LAN: 172.16.1.50
* Ubuntu 20.04 Cloud Server

### Add new Sudo User
* Use the following commands to add a new sudo user:
  * adduser username
  * usermod -aG sudo username
### Networking
* In order to set a static IP address in Ubuntu, edit the /elc/netplan/CONFIGFILENAME.yaml
* Add lines to the file to look like this:

Reference this [file.](https://github.com/ArtTHEbard/SYS265/blob/main/Ubuntu/networkconfig)

* After this file is configured, use the command `netplan apply`
### Changing Hostname
* Set the hostname by using: `hostnamectl set-hostname mgmt2-final

### Installing Ansible
Credit: [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-18-04)
* `sudo apt-add-repository ppa:ansible/ansible`
* `sudo apt update`
* `sudo apt install ansible`
### Setting Up the Inventory File
* `sudo nano inventory.txt`
* For the Windows machines: `ansible_connection=ssh`
  * `ansible_shell_type=powershell`
### Deployer User
* Create a deployer user to control Ansible and the nodes.
* `adduser deployer`
* Edit the /etc/sudoers file and add: `deployer ALL=(ALL) NOPASSWD: ALL`

### Setting Up Passwordless Login
* Create a new keypair for Deployer: `ssh-keygen -t rsa -C "final"`
* Ensure that SSH-Agent is running: `eval $(ssh-agent)`
* `ssh-add -t 14400`
* Copy the SSH public key to the other Ansible nodes: `ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@node`

### Deploying an application with Ansible.
* We decided to deploy Vim
* Write a playbook similar to this.
* Deploy the ansible application with ``
### Checking Nodes Through Ansible
* Windows: `ansible windows -i inventory.txt -m win_ping -u sjohnson@final.local --ask-pass`
* Linux: `ansible linux -m ping -i inventory.txt`
* Firewall: `ansible firewall -i inventory.txt -m ping`

### Installing Packages With Ansible
* For yum (CentOS), we create an Ansible Playbook similar to [this file. ](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Ansible/yum-playbook.yml). Run with `ansible-playbook -i inventory.txt playbook.yml`
* For apt (Ubuntu), we create an Ansible Playbook similar to [this file. ](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Ansible/apt-playbook.yml). Run with `ansible-playbook -i inventory.txt playbook.yml`

### Creating Users with Ansible
* Windows: Create a playbook that looks similar to [this file. ](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Ansible/domain-playbook.yml). Run With `ansible-playbook windows -i inventory.txt domain-playbook.yml -u sjohnson@final.local --ask-pass`
* Linux: Create a playbook that looks similar to [this file. ](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Ansible/linuxuser-playbook.yaml). Run with command `ansible-playbook -i inventory.txt linuxuser.yml`

### Deploying an Application
* To deploy vim through ansible we used [this file. ](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Ansible/vim-playbook.yml). Run with `ansible-playbook -i inventory.txt vim-playbook.yml`