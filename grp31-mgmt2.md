Ubuntu

172.16.1.16

User: ansible/Ans1ble2020!

IP Address: 172.16.1.16

Gateway: 172.16.1.2

DNS: 172.16.1.12, 172.16.1.13

   - adduser ansible
   - usermod -ag sudo ansible

To join the domain:
   - sudo tee -a /etc/apt/sources.list
   - deb http://us.archive.ubuntu.com/ubuntu/ bionic universe
   - deb http://us.archive.ubuntu.com/ubuntu/ bionic-updates universe

   - sudo systemctl disable systemd-resolved
   - sudo systemctl stop systemd-resolved
   - sudo apt update
   - sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
   - sudo realm discover group31.local
   - sudo realm join -u dc1dadmin group31.local
   - sudo nano /etc/sssd/sssd.conf

Change use_fully_qualified_names = True to use_fully_qualified_names = False
   - sudo apt-get install ansible
   - sudo apt-get install sshpass ansible -y
   - sudo apt-get install python-pip python-setuptools -y
   - sudo pip install wheel pywinrm pywinrm[kerberos]
   - ssh-keygen

Saved to location /home/ansible/.ssh/

To All Boxes Ansible is Required On:
   - ssh-copy-id -i ~/.ssh/id_rsa.pub ansible@grp31-util / grp31-dhcp1 / grp31-dhcp2 / grp31-docker

   - eval $(ssh-agent)
   - ssh-add -t 14400
   - sudo nano /etc/ansible/roles/inventory.txt

In inventory.txt:
<pre>
[centos]
grp31-util
grp31-dhcp1
grp31-dhcp2

[ubuntu]
grp31-docker
        
[linux]
grp31-dhcp1
grp31-dhcp2
grp31-docker
grp31-util

[dhcp]
grp31-dhcp1
grp31-dhcp2
        
[firewall]
grp31-fw1
</pre>

  - ansible dhcp -m ping -i /etc/ansible/roles/inventory.txt to test to make sure everything works

To Add Windows To Ansible
   - sudo apt install python3-pip
   - sudo apt-get install python3-winrm

In the hosts file:
<pre>
[win]
grp31-dc1
</pre>

   - mkdir /etc/ansible/group_vars
   - sudo chmod -r 777 /etc/ansible/
   - sudo nano /etc/ansible/group_vars/win.yaml

In win.yaml:
<pre>
---

ansible_user: ansible

ansible_password: Ans1ble2020!

ansible_connection: winrm

ansible_winrm_server_cert_validation: ignore

ansible_winrm_transport: basic

ansible_winrm_port: 5985

ansible_python_interpreter: C:\Users\ansible\AppData\Local\Programs\Python\Python38\python

</pre>

   - ansible win -m win_ping //this tests the connection to the server

To Create A Linux User with Sudo capabilities:

In /etc/ansible/roles

   - vi linux_user.yml
<pre>
---
- hosts: grp31-dhcp1
  become: true
  tasks:
     - name: ansibleuser
       user:
          name: ansibletest
          groups:
             - wheel
          state: present
          shell: /bin/bash
          system: no
          home: /home/ansibletest
</pre>

Then:
   - ansible-playbook -i inventory.txt linux_user.yml

Write the following into aptinstall.yml:
<pre>
---
  - hosts: ubuntu
    become: yes
    tasks:
       - name: install apache2
         apt: name=apache2 update_cache=yes state=latest
       - name: mod_rewrite
         apache2_module: name=rewrite state=present
         notify:
            - restart apache2
       - name: apache2
         command: systemctl start apache2
    handlers:
       - name: restart apache2
         service: name=apache2 state=restarted
</pre>

Run:

ansible-playbook -i inventory.txt aptinstall.yml --ask-become-pass

Enter password when needed. Check apache2 status on grp31-docker.