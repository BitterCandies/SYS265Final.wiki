CentOS7

DHCP1: 172.16.1.10

DHCP2: 172.16.1.11

Both are User/ansible Pass/Ans1ble2020!

   - adduser ansible
   - usermod -ag wheel ansible

New ansible accounts that don't require password for root elevation implemented on DHCP1 & 2

To Install DHCP:

yum -y install dhcp
nano /etc/dhcp/dhcpd.conf 
option domain-name "group31.local";
option domain-name-servers grp31-dc1, grp31-dc2;
default-lease-time 3600; 
max-lease-time 7200;
authoritative;

subnet 192.168.56.0 netmask 255.255.255.0 {
        option routers                  172.16.1.2;
        option subnet-mask              255.255.255.0;
        option domain-search            "group31.local";
        option domain-name-servers      192.168.56.1;
        range   192.168.56.200   192.168.56.254;
}

And for DHCP2:
option domain-name "group31.local";
option domain-name-servers grp31-dc1, grp31-dc2;
default-lease-time 3600; 
max-lease-time 7200;
authoritative;

subnet 192.168.56.0 netmask 255.255.255.0 {
        option routers                  172.16.1.2;
        option subnet-mask              255.255.255.0;
        option domain-search            "group31.local";
        option domain-name-servers      192.168.56.1;
        range   192.168.56.100   192.168.56.199;
}

systemctl start dhcpd
systemctl enable dhcpd
firewall-cmd --add-service=dhcp --permanent 
firewall-cmd --reload 