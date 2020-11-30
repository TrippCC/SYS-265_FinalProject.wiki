**DCHP is a vital part of any internal network, as manually setting IP Addresses on a large scale is not only difficult but a waste of time and resources. By configuring this, we are setting the groundwork for a very scalable environment. Once this is enabled, any machines that join the domain will be given an address inside of the ranges we set.**

#### First Time Setup
1. This server is running CentOS 7, and the first thing that we done after logging in is to set a static IP address on the server. For this project, dhcp01 will be set to 172.16.1.10. This was done easily by running nmtui. From there, our configuration is as follows:
    1. Addresses - 172.16.1.15
    1. Gateway - 172.16.1.2
    1. DNS Servers - 172.16.1.12 & 172.16.1.12
    1. Search domains - final.local
1. Now that we have an IP address set, we can test it by running ping 8.8.8.8 and ping 172.16.1.14, which tested our external and internal connections.
1. After this, we joined the domain using documentation that is found [here](https://github.com/TrippCC/SYS-265_FinalProject/wiki/Join-Domain---Linux).

#### DHCP Installation
1. On the system itself or through using PuTTy on another machine download the DHCP package:
    1. `sudo yum install dhcp`

#### DHCP Configuration File
1. Once the DHCP package is installed, we must edit the configuration file so that the service does what we want it to do:
    1. `sudo vi /etc/dhcp/dhcpd.conf`
1. Now that the file is opened, enter this into the file exactly:
```
subnet 172.16.1.0 netmask 255.255.255.0 {
	(TAB)option routers 172.16.1.2;
	(TAB)option subnet-mask 255.255.255.0;
	(TAB)option domain-name “final.local”;
	(TAB)option domain-name-servers 172.16.1.12 172.16.1.13;
	(TAB)range 172.16.1.100 172.16.1.150;
}
```
1. If everything was inputted correctly, then running `systemctl start dhcpd`, `systemctl enable dhcpd`, and `systemctl status dhcpd` should all work without any issue.

### Firewall Configuration
1. At this point, DHCP is ready to start issuing out IP Addresses, but we first need to edit the firewall to allow for any incoming requests to come through.
    1. `firewall-cmd --add-service-dhcp --permament`
    1. `firewall-cmd --reload`
    1. `firewall-cmd --list-all`
