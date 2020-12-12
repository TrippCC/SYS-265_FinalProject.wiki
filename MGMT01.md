#### First Time Setup
1. This server is running Microsoft Windows Server 2016, and the first thing that we did after logging in is to set a static IP address on the server. For this project, MGMT01 will be set to 172.16.1.14. This can be easily done from Control Panel. Our configuration is as follows:
    1. Addresses - 172.16.1.15
    1. Gateway - 172.16.1.2
    1. DNS Servers - 172.16.1.12 & 172.16.1.13
1. Now that we have the IP set, we can test it by running `ping 8.8.8.8` and `ping 172.16.1.2', which tested our external and internal connections. 
1. After this we joined the domain through My PC Properties using a valid administrator account. 

After this is done, MGMT01 serves as a way to connect and manage all the other servers in our network.