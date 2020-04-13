First, for both of the VMs in VSphere, we need to change their network adapters so they are on the LAN network.

After booting up dc1, you will need to change administrator password in order to start using it. After doing that, use sconfig to change IP and such. First change Windows Update Settings to Manual, Go to Network Settings and go to the one adapter connected to change network adapter address to static, 172.16.1.12, subnet to 255.255.255.0, and gateway to 172.16.1.2. Then set the DNS servers to the same as the gateway. Do not enter anything in for alternate DNS. Return to the main menu and change the computer name to "dc1-sys" and then continue to restart the server. When restarted we must install AD Domain Services as well as the Forest. First launch powershell by typing "powershell" into command line, then install these with the commands below.

#Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

#Install-ADDSForest -DomainName sys.local

Say yes to the prompt and your server will be restarted after these are installed. After doing this go to mgmt1 and set that up so we can add some domain users and domain admins onto our domain (Go to mgmt1 setup for steps on how to do that).

For dc2, do the follow the same steps up except for the DNS being 172.16.1.12 and IP being 172.16.1.13 until installing a forest. After Installing Windows Feature AD-Domain-Services, run this command to make it redundant to the primary one.

#Install-ADDSDomainController -DomainName "sys.local" -credential $(get-credential)

A window will pop up where you will insert creds of domain admin on sys.local domain like "sys\rich.nadeau-adm" for example. It will ask for SafeModeAdministratorPassword which is Admin password for dc2, then Press Y for yes and it should install and sychronize the Domain Controller to the main one meaning that they are now redundant to each other.