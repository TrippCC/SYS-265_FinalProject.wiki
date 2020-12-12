**Here we’ll show you how to add your Linux system to a Microsoft Windows Active Directory (AD) domain through the command line. This will allow for many things, but the main importance is that we will be able to SSH into the Linux server from our Active Directory accounts.**
#### Preparing CentOS
1. Install these packages:
    1. `yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`
1. Then confirm that `/etc/resolv.conf` contains your domain and the correct DNS nameservers.

#### Preparing Ubuntu
1. Install these packages:
    1. `sudo apt-get -y install realmd sssd sssd-tools samba-common krb5-user packagekit samba-common-bin samba-libs adcli ntp`
1. Follow the prompts displayed on screen. 
   
#### Joining to the Windows Domain
1. `realm join --user=<admininstrator-account> final.local`
1. Once the command finishes, you can run `realm list` to confirm that you are in the domain. The computer object should now be shown in your Active Directory manager.