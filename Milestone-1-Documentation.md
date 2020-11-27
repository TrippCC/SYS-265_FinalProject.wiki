## Setting up firewall: 

First, make sure to go into the settings and make network adapter 2 part of the LAN.

Select the setting that allows you to change the IP address is of the interfaces.

EM0 and EM1 are WAN and LAN respectively. 

Change the WAN IP address to 10.0.17.2

Change the LAN IP address to 172.16.1.2

### For the subsequent questions that it asks you when setting up the IP address follow these pointers: 

no VLAN’s 

the WAN upstream gateway address is 10.0.17.2 

we are not using IPv6 on either interface

we are not using the firewall for DHCP on the LAN 

lastly do not revert to HTTP

## Setting up DHCP:

On the system it self or through using PuTTy on another machine download the dhcp package:
sudo yum install dhcp

Now you need manipulate the dhcp config file.

vi /etc/dhcp/dhcpd.conf (note you must have root-level access to open and change this file)


