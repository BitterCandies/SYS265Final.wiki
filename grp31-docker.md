<pre>
grp31-docker:
LAN: 172.16.1.5
Ubuntu

User/Admin Pass/Admin2020!
Gateway: 172.16.1.2
DNS: 172.16.1.12, 172.16.1.13

     adduser ansible
     usermod -ag sudo ansible

To join the domain:
     sudo tee -a /etc/apt/sources.list 
     deb http://us.archive.ubuntu.com/ubuntu/ bionic universe
     deb http://us.archive.ubuntu.com/ubuntu/ bionic-updates universe


     sudo systemctl disable systemd-resolved
     sudo systemctl stop systemd-resolved
     sudo apt update
     sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-     common-bin oddjob oddjob-mkhomedir packagekit
     sudo realm discover group31.local
     sudo realm join -u dc1dadmin group31.local

     sudo nano /etc/sssd/sssd.conf
Change use_fully_qualified_names = True to use_fully_qualified_names = False
     sudo apt-get install docker
     sudo apt-get install docker-compose

*Followed part of the original lab

As root:
     apt update
     apt install apt-transport-https ca-certificates curl software-properties-common
     curl -fssl https://download.docker.com/lunx/ubuntu/gpg | sudo apt-key add -
     add-apt-repository “deb [arch=amd64] https://download.docker.com/lunx/ubuntu bionic stable”
     apt update
     apt-cache policy docker-ce
     apt install docker-ce
     systemctl status docker

Installing MongoDB
Go to docker
In Admin’s home directory /home/admin/:
     mkdir docker
     cd docker
     firewall-cmd --add-port 8081/tcp --permanent
     firewall-cmd --reload
     vi stack.yml

version: '3.1'

services:

  mongo:
    image: mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: Admin2020!

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: Admin2020!

Then do:

     docker-compose -f stack.yml up

Wait for it to initialize
Connect to http://grp31-docker:8081