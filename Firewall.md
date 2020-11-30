**In our environment, the Firewall is what our servers use to reach the outside the internet. Failing to configure this properly can lead to issues down the line. 

#### Setting up the firewall: 
1. First, make sure to go into the vCenter and make Network Adapter #2 part of the LAN. Network Adapter #1 should still be set to the WAN. 
1. Select the setting that allows you to change the IP address of the interfaces.
    1. Change the WAN IP (EM0) address to 10.0.17.2
    1. Change the LAN IP (EM1) address to 172.16.1.2
1. For the subsequent questions:
    1. We do not require VLAN’s
    1. The WAN upstream gateway address is 10.0.17.2 
    1. No IPv6
    1. No Firewall for DHCP on the LAN
    1. Do not revert to HTTP

#### Web GUI
1. Later on, once WKS01/02 are set up, navigate to 172.16.1.2 and access the Web GUI using admin/pfense. Follow the setup wizard. After this, the firewall is complete.