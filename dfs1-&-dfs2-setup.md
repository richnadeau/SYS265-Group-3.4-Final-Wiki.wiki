First thing before starting up you will want to change network adapter to LAN.

When powered up, we will want to configure the network settings on the windows server by using sconfig like we did with the domain controllers. IP for dfs1 will be 172.16.1.11 and dfs2 172.16.1.12. Change the hostnames of the machine to dfs1-sys and dfs2-sys before adding them to the domain, then you can add them to the domain. 

Back on mgmt1, add both servers so that we can manage them. Install file server roles on dfs1 & dfs2. Then add a file share through computer management for both of them. You will now be able to access the file shares by typing in file explorer the remote locations for the shares (\\dfs1-sys\fileshare for example).

Through mgmt1, install some features through the Add Roles and Features: DFS namespaces, DFS replication, and DFS management tools feature. On dfs1 & dfs2 install DFS replication as a feature through Add Roles and Features.