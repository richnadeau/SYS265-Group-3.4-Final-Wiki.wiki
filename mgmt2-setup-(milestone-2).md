Make sure to switch network adapter to LAN before starting.

To configure network on mgmt2 go and edit config file /etc/netplan/50-cloud-init.yaml

#sudo vi /etc/netplan/50-cloud-init.yaml

[50-cloud-init.yaml](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/50-cloud-init.yaml)

#sudo netplan apply

Then, let's change the hostname to mgmt2-sys

#hostnamectl set-hostname mgmt2-sys

#sudo vi /etc/cloud/cloud.cfg

[cloud.cfg](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/cloud.cfg)

Creating Deployer

#adduser deployer

#sudo usermod sudo deployer

Getting ansible installed

#sudo apt-add-repository ppa:ansible/ansible

#sudo apt-get update

#sudo apt-get install sshpass ansible -y

#sudo apt-get install python-pip python-setuptools -y

#sudo pip install wheel pywinrm pywinrm[kerberos]

** Make sure you add deployer sudo users on all linux machines in your system **

Add public key to deployer accounts
* Ansible controller can't access other machines if there is no ssh key, so we have to share mgmt2's public key in order for it to work.

On mgmt2-sys:

#ssh-keygen -t rsa

#ssh-copy-id deployer@X-sys (fill in X with machines you need to share key with)

For Ansible to work on windows, we can download and run a script on each of our windows devices to ensure that it will work on it. On powershell on you target windows server, run these following commands.

#wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1

Use administrator powershell to run the script then your windows server should be all set for Ansible.

Here is the [inventory.txt](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/inventory.txt)

Here is a playbook for getting yum packages installed on remote servers - [yum.yml](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/yum.yml)

#ansible-playbook -i inventory.txt roles/yum.yml --extra-vars "ansible_sudo_pass=(password)"

Here is a playbook for getting apt packages installed on remote servers - [apt.yml](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/apt.yml)

#ansible-playbook -i inventory.txt roles/apt.yml --extra-vars "ansible_sudo_pass=(password)"

Here is a playbook for getting local Linux users created on multiple Linux machines - [localuser.yml](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/localuser.yml)

#ansible-playbook -i inventory.txt roles/localuser.yml --extra-vars "ansible_sudo_pass=(password)"

Finally, Here is a playbook for adding a domain admin to the sys.local domain - [domainuser.yml](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/mgmt2/domainuser.yml)

#ansible-playbook -i inventory.txt roles/domainuser.yml --ask-pass