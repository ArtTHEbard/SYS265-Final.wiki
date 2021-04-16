Configuration:
* WAN: 10.0.17.12
* LAN 172.16.1.2
* PFSense Firewall

### Basic Configuration
* As we are re-using the Firewall from previous projects, the WAN configuration is already in place. 
* Using the PFSense menu option 2, assign the LAN IP to reflect the new environment IP. 
* Enable DHCP on the firewall for now, so that we can network the other devices easier until we get our DHCP server up and running. 

### Web Configuration
* Log into the PfSense Web Client from a Workstation. 
* Start the Setup Wizard from the System dropdown menu
* Set the Domain to "final"
* Configure the DNS servers to be Primary: 172.16.1.12 Secondary: 172.16.1.13
* Ensure that Static IP and Gateway Information is adjusted to match the current project. 
### Deployer User
* Create a deployer user to control Ansible and the nodes.
* `adduser deployer`
* Edit the /etc/sudoers file and add: `deployer ALL=(ALL) NOPASSWD: ALL`