First, for both of the VMs in VSphere, we need to change their network adapters so they are on the LAN network.

After booting up dc1, you will need to change administrator password in order to start using it. After doing that, use sconfig to change IP and such. First change Windows Update Settings to Manual, Go to Network Settings and go to the one adapter connected to change network adapter address to static, 172.16.1.12, subnet to 255.255.255.0, and gateway to 172.16.1.2. Then set the DNS servers to the same as the gateway. Do not enter anything in for alternate DNS. Return to the main menu and change the computer name to "dc1-sys" and then continue to restart the server. When restarted we must install AD Domain Services as well as the Forest. First launch powershell by typing "powershell" into command line, then install these with the commands below.

#Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

#Install-ADDSForest -DomainName sys.local

Say yes to the prompt and your server will be restarted after these are installed.

