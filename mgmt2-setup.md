Make sure to switch network adapter to LAN before starting.

To configure network on mgmt2 go and edit config file /etc/netplan/50-cloud-init.yaml

#sudo vi /etc/netplan/50-cloud-init.yaml

Then, let's change the hostname to mgmt2-sys

#hostnamectl set-hostname mgmt2-sys

#sudo vi /etc/cloud/cloud.cfg