First thing before starting up you will want to change network adapter to LAN.

When powered up, we will want to configure the network settings on the windows server by using sconfig like we did with the domain controllers. IP for dfs1 will be 172.16.1.11 and dfs2 172.16.1.12. Change the hostnames of the machine to dfs1-sys and dfs2-sys before adding them to the domain, then you can add them to the domain. 

Back on mgmt1,