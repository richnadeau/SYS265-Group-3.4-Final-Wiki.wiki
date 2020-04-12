Before turning on the fw1 VM in VSphere, go to settings, and change network adapter 2 from WAN to LAN and make note of it's MAC Address.

Power on the pfSense firewall. Then type in 1 to assign interfaces to the network adapters (Net adapter 1 being WAN and Net adapter 2 being LAN). You can find out which is which by looking at Mac addresses of network adapters on VSphere.

After assigning WAN/LAN interfaces, we need to set the interfaces' IP address. Type in 2 to start and then 1 to set up the WAN. For this we do not want DHCP, our static address will be the one assigned to us (10.0.17.34), 24 subnet bit count, upstream gateway should be set to 10.0.17.2, we are not configuring IPv6 at all so you can skip through that by saying no and pressing enter with nothing inserted for none, and do not revert to http.

Do the same thing by typing in 2 to set up interface again, this time we are setting up LAN address so type in 2 again. The LAN address to set this up to is 172.16.1.2, 24 bit subnet count, press enter for none because this is a LAN connection, do not configure IPv6 press enter for nothing again, do not enable dhcp server on LAN, and do not revert to http.