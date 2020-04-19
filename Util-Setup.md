Before starting util, change network adapter to LAN.

When logged in setup using nmtui. IP address: 172.16.1.20/24 Gateway: 172.16.1.2 DNS Servers: 172.16.1.12  172.16.1.13 Make sure to enable connection too.

To join the domain you must first install all these packages, then you can join the domain.

#sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

#realm join --user=rich.nadeau-adm@sys.local sys.local

Now you are domain joined!