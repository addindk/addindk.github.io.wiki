Alle servere oprettes som udgangspunkt hos DigitalOcean i region ams3 (Amsterdam 3) image type $10/mo med private network enabled og ssh key: addin.dk

Password ændres på alle servere:

    passwd

Timezone ændres på alle servere:

    dpkg-reconfigure tzdata

Vælg Europe og derefter Copenhagen

Update

    apt-get update

#Postgresql

Create the file /etc/apt/sources.list.d/pgdg.list, and add a line for the repository

    deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main

Import the repository signing key, and update the package lists

    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo apt-get update
    apt-get install postgresql-9.4
    apt-get install postgresql-9.4-postgis-2.1
    apt-get install libpq-dev

##Nodejs
    apt-get install build-essential
    apt-get install libssl-dev
    apt-get install git

    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.26.1/install.sh | bash
    nvm install 0.12.7
    npm install -g upstarter

## Firewall
Tillad kun ssh adgang fra din ip-adresse (udskift myip med din ip-adresse).
```
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
sudo iptables -A INPUT -p tcp -s myip --dport 22 -i eth0 -j ACCEPT
sudo iptables -A OUTPUT -p tcp -d myip --sport 22 -o eth0 -m state --state ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -I OUTPUT -o eth0 -d 0.0.0.0/0 -j ACCEPT
sudo iptables -I INPUT -i eth0 -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i eth1 -j ACCEPT
sudo iptables -A OUTPUT -o eth1 -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP
```
Gem firewall opsætningen

    sudo apt-get install iptables-persistent

Hvis du ændrer i firewall opsætningen så brug kommandoerne:

    iptables-restore < /etc/iptables/rules.v4
    ip6tables-save > /etc/iptables/rules.v6

#Proxy

##Hosts

    nano /etc/hosts
    10.133.34.27 postgresql
    
