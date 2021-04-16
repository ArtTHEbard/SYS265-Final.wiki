Configuration:
* LAN: 172.16.1.5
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
* Set the hostname by using: `hostnamectl set-hostname docker1-final`
### Deployer User
* Create a deployer user to control Ansible and the nodes.
* `adduser deployer`
* Edit the /etc/sudoers file and add: `deployer ALL=(ALL) NOPASSWD: ALL`
### Installing and Configuring Docker
* Use the following commands to install and configure Docker on your machine. 
  * `sudo apt update`
  * `sudo apt install apt-transport-https ca-certificates curl software-properties-common`

  * `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

  * `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

  * `sudo apt update`

  * `apt-cache policy docker-ce`

  *  This should be your output form the last command: docker-ce:
 
` Installed: (none)`
  `Candidate: 5:19.03.9~3-0~ubuntu-focal`
  `Version table:`
     `5:19.03.9~3-0~ubuntu-focal 500`
        `500 https://download.docker.com/linux/ubuntu focal/stable amd64 Packages`
  * `sudo apt install docker-ce`

  * Check the status of docker `sudo systemctl status docker`
### Install Docker Compose
* Use these commands to install Docker Compose
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

* `sudo chmod +x /usr/local/bin/docker-compose`

* `docker-compose --version`

* This command should show the version number. 
### Installing Gitea
* We decided to deploy Gitea to act as a company Wiki. 
* Create a new folder labeled "gitea" in the home directory. 
* Compose the following Docker File: [Docker File](https://github.com/ArtTHEbard/SYS265-Final/blob/main/Docker/gitea/docker-compose.yml)
* Run `docker-compose up -d`
### Configure Gitea
* On MGMT01, access Docker-Final through a web browser on port 3000, and select "Register".
* Use the following configuration to set up Gitea:
  * Host: db:5432
  * User: gitea
  * Password: gitea
  * Name: gitea
* Select Install. 
* Reload the page. If you are disconnected, navigate back to the Gitea client, and hit register again. Create a new user. 