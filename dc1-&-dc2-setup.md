First, for both of the VMs in VSphere, we need to change their network adapters so they are on the LAN network.

After booting up dc1, you will need to change administrator password in order to start using it. After doing that, use sconfig to change IP and such. First change Windows Update Settings to Manual, Go to Network Settings and go to the one adapter connected to change network adapter address to static, 172.16.1.12, subnet to 255.255.255.0, and gateway to 172.16.1.2. Then set the DNS servers to the same as the gateway. Do not enter anything in for alternate DNS. Return to the main menu and change the computer name to "dc1-sys" and then continue to restart the server. When restarted we must install AD Domain Services as well as the Forest. First launch powershell by typing "powershell" into command line, then install these with the commands below.

#Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

#Install-ADDSForest -DomainName sys.local

Say yes to the prompt and your server will be restarted after these are installed.

For dc2, do the follow the same steps up until installing a forrest. We are going to make the process easier through installing the ADDSForest through the GUI. To do this, add dc2 to domain. Join the domain by going into sconfig and selecting Join to a Domain. Change the DNS in Network Settings to dc1 (172.16.1.12). With dc2 being added to the domain, you should now be able to see your server in mgmt01.