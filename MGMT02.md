#### First Time Setup
1. This server is running Linux Ubuntu, and the first thing we needed to do after logging in is to set a static IP address on the server. For this project, MGMT02 will be set to 172.16.1.151. This can be easily done by setting up a static netplan. We need to configure the file `/etc/netplan/99_config.yaml` to represent this. It can be done by following this:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
     dhcp4: no
     addresses: [172.16.1.151/24]
     gateway4: 172.16.1.2
     nameservers:
       addresses: [172.16.1.12,172.16.1.13]
```
2. After saving and exiting the file, we run `sudo netplan apply` and then test the addressing by running `ping 8.8.8.8` and `ping 172.16.1.14`.
3. After this, we joined the domain using documentation that is found [here](https://github.com/TrippCC/SYS-265_FinalProject/wiki/Join-Domain---Linux).

#### Ansible Controller Setup
todo - ZACH