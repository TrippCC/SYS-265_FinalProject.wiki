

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



