Group policy object to move W1 & W2 user profile & home directory
* Create OU for W1 & W2 under Active Directory Users and Computers by right clicking and saying "New Organizational Unit) named "File Share"
* Under Computers, drag and drop W1 and W2 into the new OU
* In Group Policy Management on mgmt1, right click on the OU that will have shown up and create a new Group Policy to be applied to that OU
* Name the group policy something that is representative of what it will be doing
* Right click on the new policy and edit
* Navigate to User Configuration > Policies > Windows Settings > Folder Redirection > Right click AppData (Roaming)and select Properties
* Choose Basic Setting, put in your target folder location (DFS share) for the root path, and apply and ok.
* In the settings tab, the following should be checked off: Grant the user exclusive rights to Desktop & Move contents of Desktop to new location

* In the same GPO, navigate to: Computer Configuration > Policies > Administrative Templates: Policy, System, User Profiles. Click on that. 
* Enable “Set roaming profile path for all users logging into this computer.” setting
* Set the file path you want, apply, and ok

In the same OU with W1 and W2, create a new GPO and link it there. 
We will be creating a GPO to allow remote connection between the two.
* First, make sure your Windows Firewall has an exception to allow inbound remote desktop exceptions.
* In GP, expand Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections > enable the policy "Allow Users to connect remotely using Remote Desktop Services"
* Add users/groups to remote desktop users group by: expand Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups. Right click on "Restricted Groups" and select "add group".
* In the text box enter "remote desktop users". Click ok. "Add" Members of this group- click on browse, enter "Domain Users", check names, and click Ok!
* On W1 and W2 in powershell run the following command:
gpupdate /force
* You should now be able to remotely connect between the two PCs