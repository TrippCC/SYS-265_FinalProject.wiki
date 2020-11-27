## Setting up firewall: 

First, make sure to go into the settings and make network adapter 2 part of the LAN.

Select the setting that allows you to change the IP address of the interfaces.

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

On the system itself or through using PuTTy on another machine download the dhcp package:
sudo yum install dhcp

### Now you need to manipulate the dhcp config file.

vi /etc/dhcp/dhcpd.conf (note you must have root-level access to open and change this file)

And enter this into the file exactly:

subnet 172.16.1.0 netmask 255.255.255.0 {

	(TAB)option routers 172.16.1.2;

	(TAB)option subnet-mask 255.255.255.0;

	(TAB)option domain-name “final.local”;

	(TAB)option domain-name-servers 172.16.1.12 172.16.1.13;

	(TAB)range 172.16.1.100 172.16.1.150;

}

systemctl start dhcpd

systemctl enable dhcpd

systemctl status dhcpd

### Allow firewall to receive requests:

firewall-cmd --add-service-dhcp --permament

firewall-cmd --reload

firewall-cmd --list-all



