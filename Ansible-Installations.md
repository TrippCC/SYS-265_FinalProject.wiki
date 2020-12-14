**We were unable to get Ansible to run on the various systems, but here are the playbooks that we had set up in place.**

#### Install a yum package
```
# ansible-playbook yum.yml

- name: install yum package on all hosts
  hosts: "*"
  tasks:
     - name: install php7.2
       apt:
         name: php7.2
         state: present
         update_cache: true
       become: true
       when: ansible_os_family == 'RedHat'
```
#### Install an apt package
```
# ansible-playbook apt.yml

- name: install apt package on all hosts
  hosts: "*"
  tasks:
     - name: install php7.2
       yum:
         name: php7.2
         state: present
         update_cache: true
       become: true
       when: ansible_os_family == 'Debian'
```

#### Add SSH User
n/a

#### Add Windows User
n/a