Before starting VMs, change network adapter to be on LAN rather than WAN. When powering on the dhcp boxes login as root creds (found in default credentials).

Set up the network using nmtui. Address: 172.16.1.3/24  Gateway: 172.16.1.2  DNS servers: 172.16.1.12 172.16.1.13  Search domains: sys.local (NOTE: will be same for dhcp 2 just change Address to 172.16.1.4/24) and then make sure you select automatically connect this connection before exiting. Also, Change hostname to dhcp1-sys or dhcp2-sys.

#systemctl restart network

We are now going to add dhcpadmin as a sudo user for both of these boxes

#useradd dhcpadmin

#passwd dhcpadmin

#usermod -aG wheel dhcpadmin

Now you can logout as root and use dhcpadmin instead. Next, Install dhcp with  yum. Then configure dhcp config.

#sudo yum install dhcp -y

#sudo vi /etc/dhcp/dhcpd.conf

[dhcp1 config file](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/dhcp/dhcpd1.conf)

[dhcp2 config file](https://github.com/richnadeau/SYS265-Group-3.4-Final-Wiki/blob/master/dhcp/dhcpd2.conf)

After configuring dhcp, start and enable the service on the server and test on w1 or w2 to make sure it is working.

#systemctl start dhcpd

#systemctl enable dhcpd

You will be all set after that!
