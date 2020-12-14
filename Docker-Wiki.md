**Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. In our environment we set up and hosted a Nextcloud server.**

#### First Time Setup
1. This server is running Linux Ubuntu, and the first thing we needed to do after logging in is to set a static IP address on the server. For this project, MGMT02 will be set to 172.16.1.5. This can be easily done by setting up a static netplan. We need to configure the file `/etc/netplan/99_config.yaml` to represent this. It can be done by following this:
```
network:
  renderer: networkd
  ethernets:
    ens160:
     dhcp4: no
     addresses: [172.16.1.5/24]
     gateway4: 172.16.1.2
     nameservers:
       addresses: [172.16.1.12,172.16.1.13]
   version: 2
```
2. After saving and exiting the file, we run `sudo netplan apply` and then test the addressing by running `ping 8.8.8.8` and `ping 172.16.1.14`.
3. We then join the domain using the steps outlined [here](https://github.com/TrippCC/SYS-265_FinalProject/wiki/Join-Domain---Linux).

#### Docker Installation
```
sudo apt update

sudo apt install apt-transport-https ca-certificates curl software-properties-common

curl -fSSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"

sudo apt update

apt-cache policy docker-ce

sudo apt install docker-ce

sudo systemctl status docker
```

#### Nextcloud Installation
```
sudo docker pull nextcloud

sudo docker run -d -p 8080:80 nextcloud
```
#### Nextcloud Testing
Browse to http://172.16.1.5:8080 on one of FINAL.LOCAL's workstations

#### Nextcloud Configuration
Follow the on-screen instructions according to your preferences.