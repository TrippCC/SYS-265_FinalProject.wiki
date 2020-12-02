**Utility01 will be a system that we provisioned with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements. In this document we will document the steps we took to configure and set up the server.**
#### First Time Setup
1. This server is running CentOS 7, and the first thing that we need to do after logging in is to set a static IP address on the server. For this project, utility01 will be set to 172.16.1.15. This can be  done easily by running `nmtui`. From there, our configuration is as follows:
    1. Addresses - 172.16.1.15
    1. Gateway - 172.16.1.2
    1. DNS Servers - 172.16.1.12 & 172.16.1.12
    1. Search domains - final.local
1. Now that we have an IP address set, we can test it by running `ping 8.8.8.8` and `ping 172.16.1.14`, which tests our external and internal connections.
1. After this, we can join the domain using documentation that is found [here](https://github.com/TrippCC/SYS-265_FinalProject/wiki/Join-Domain---Linux).
#### Ansible
TODO