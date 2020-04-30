CentOS 7

172.16.1.15

User/grp31admin Pass/Admin2020!

Gateway: 172.16.1.2

DNS: 172.16.1.12, 172.16.1.13

   - adduser ansible
   - usermod -ag wheel ansible

New ansible account that doesn't require password for root elevation implemented

   - yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y
   - realm join --user=dc1dadmin group31.local
 
   - sudo nano /etc/sssd/sssd.conf

Change use_fully_qualified_names = True to use_fully_qualified_names = False
