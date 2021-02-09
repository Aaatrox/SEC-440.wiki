Before starting anything, power down all VMs and change their network adapters to the correct network:
* vyos1 Adapter 1 - WAN
* vyos1 Adapter 2 - LAN
* vyos2 Adapter 1 - WAN
* vyos2 Adapter 2 - LAN
* web01 - LAN
* xubuntu-lan - LAN
* xubuntu-wan - WAN

# vyOS Configuration
## vyos1
|Username|Password|
|--------|--------|
|vyos|(Champ Password)|
```
vyos@vyos:~$ configure
vyos@vyos# set system host-name vyos1
vyos@vyos# set system name-server 10.0.17.2
vyos@vyos# del interfaces ethernet eth0 address
vyos@vyos# set interfaces ethernet eth0 description "WAN"
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.23/24
vyos@vyos# set interfaces ethernet eth1 description "LAN"
vyos@vyos# set interfaces ethernet eth1 address 10.0.5.2/24
vyos@vyos# set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```
#### DNS
```
vyos@vyos# set service dns forwarding system
vyos@vyos# set service dns forwarding listen-address 10.0.5.2
vyos@vyos# set service dns forwarding allow-from 10.0.5.0/24
```
#### NAT
```
vyos@vyos# set nat source rule 10 description "LAN-to-WAN"
vyos@vyos# set nat source rule 10 outbound-interface eth0
vyos@vyos# set nat source rule 10 source address 10.0.5.0/24
vyos@vyos# set nat source rule 10 translation address masquerade
vyos@vyos# set nat destination rule 10 description "HTTP-to-WEB01"
vyos@vyos# set nat destination rule 10 inbound-interface eth0
vyos@vyos# set nat destination rule 10 translation address 10.0.5.100
vyos@vyos# set nat destination rule 10 destination port 80
vyos@vyos# set nat destination rule 10 protocol tcp
vyos@vyos# set nat destination rule 20 description "SSH-to-WEB01"
vyos@vyos# set nat destination rule 20 inbound-interface eth0
vyos@vyos# set nat destination rule 20 translation address 10.0.5.100
vyos@vyos# set nat destination rule 20 destination port 22
vyos@vyos# set nat destination rule 20 protocol tcp
```
#### VRRP
```
vyos@vyos# set high-availability vrrp group wangroup13 interface eth0
vyos@vyos# set high-availability vrrp group wangroup13 virtual-address 10.0.17.83/24
vyos@vyos# set high-availability vrrp group wangroup13 vrid 163
vyos@vyos# set high-availability vrrp group wangroup13 priority 255
vyos@vyos# set high-availability vrrp group wangroup13 no-preempt
vyos@vyos# set high-availability vrrp group langroup13 interface eth1
vyos@vyos# set high-availability vrrp group langroup13 virtual-address 10.0.5.1/24
vyos@vyos# set high-availability vrrp group langroup13 vrid 10
vyos@vyos# set high-availability vrrp group langroup13 priority 255
vyos@vyos# set high-availability vrrp group langroup13 no-preempt
vyos@vyos# commit
vyos@vyos# save
```

## vyos2
|Username|Password|
|--------|--------|
|vyos|(Champ Password)|
```
vyos@vyos:~$ configure
vyos@vyos# set system host-name vyos2
vyos@vyos# set system name-server 10.0.17.2
vyos@vyos# del interfaces ethernet eth0 address
vyos@vyos# set interfaces ethernet eth0 description "WAN"
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.63/24
vyos@vyos# set interfaces ethernet eth1 description "LAN"
vyos@vyos# set interfaces ethernet eth1 address 10.0.5.3/24
vyos@vyos# set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
vyos@vyos# commit
vyos@vyos# save
```
#### DNS
```
vyos@vyos# set service dns forwarding system
vyos@vyos# set service dns forwarding listen-address 10.0.5.3
vyos@vyos# set service dns forwarding allow-from 10.0.5.0/24
```
#### NAT
```
vyos@vyos# set nat source rule 10 description "LAN-to-WAN"
vyos@vyos# set nat source rule 10 outbound-interface eth0
vyos@vyos# set nat source rule 10 source address 10.0.5.0/24
vyos@vyos# set nat source rule 10 translation address masquerade
vyos@vyos# set nat destination rule 10 description "HTTP-to-WEB01"
vyos@vyos# set nat destination rule 10 inbound-interface eth0
vyos@vyos# set nat destination rule 10 translation address 10.0.5.100
vyos@vyos# set nat destination rule 10 destination port 80
vyos@vyos# set nat destination rule 10 protocol tcp
vyos@vyos# set nat destination rule 20 description "SSH-to-WEB01"
vyos@vyos# set nat destination rule 20 inbound-interface eth0
vyos@vyos# set nat destination rule 20 translation address 10.0.5.100
vyos@vyos# set nat destination rule 20 destination port 22
vyos@vyos# set nat destination rule 20 protocol tcp
```
#### VRRP
```
vyos@vyos# set high-availability vrrp group wangroup13 interface eth0
vyos@vyos# set high-availability vrrp group wangroup13 virtual-address 10.0.17.83/24
vyos@vyos# set high-availability vrrp group wangroup13 vrid 163
vyos@vyos# set high-availability vrrp group wangroup13 priority 254
vyos@vyos# set high-availability vrrp group wangroup13 no-preempt
vyos@vyos# set high-availability vrrp group langroup13 interface eth1
vyos@vyos# set high-availability vrrp group langroup13 virtual-address 10.0.5.1/24
vyos@vyos# set high-availability vrrp group langroup13 vrid 10
vyos@vyos# set high-availability vrrp group langroup13 priority 254
vyos@vyos# set high-availability vrrp group langroup13 no-preempt
vyos@vyos# commit
vyos@vyos# save
```

# xUbuntu Configuration
## xubuntu-lan
|Username |Password|
|---------|--------|
|champuser|(Champ Password)|
```
champuser@xubuntu:~$ sudo hostnamectl set-hostname xubuntu-lan
champuser@xubuntu:~$ nmtui
```
* Hostname - xubuntu-lan
* IP Address - 10.0.5.6/24
* Gateway Address - 10.0.5.1
* DNS Addresses - 10.0.5.1, 10.0.5.2, 10.0.5.3
```
champuser@xubuntu:~$ sudo apt-get install -y net-tools
champuser@xubuntu:~$ sudo apt-get install -y curl
```

## xubuntu-wan
|Username|Password|
|--------|--------|
|champuser|(Champ Password)|
```
champuser@xubuntu:~$ sudo hostnamectl set-hostname xubuntu-wan
champuser@xubuntu:~$ nmtui
```
* Hostname - xubuntu-wan
* IP Address - 10.0.17.43/24
* Gateway Address - 10.0.17.2
* DNS Address - 10.0.17.2
```
champuser@xubuntu:~$ sudo apt-get install -y net-tools
champuser@xubuntu:~$ sudo apt-get install -y curl
```

# Web01 Configuration
|Username|Password|
|--------|--------|
|root|(Champ Password)|

Create a named sudo user
```
[root@localhost ~]# nmtui
```
* Hostname - web01
* IP Address - 10.0.5.100/24
* Gateway Address - 10.0.5.1
* DNS Addresses - 10.0.5.1, 10.0.5.2, 10.0.5.3
```
[root@localhost ~]# systemctl restart network
[root@localhost ~]# yum -y update
[root@localhost ~]# yum -y install openssh-server openssh-clients
[root@localhost ~]# yum -y install httpd
[root@localhost ~]# systemctl start httpd
[root@localhost ~]# systemctl enable httpd
[root@localhost ~]# systemctl start sshd
[root@localhost ~]# systemctl enable sshd
[root@localhost ~]# firewall-cmd --zone=public --add-port=80/tcp --permanent
[root@localhost ~]# firewall-cmd --zone=public --add-port=22/tcp --permanent
[root@localhost ~]# firewall-cmd --reload
[root@localhost ~]# vi /etc/ssh/sshd_config
```
* Change _PermitRootLogin_ to **no**
* Put a **#** before _ChallengeResponseAuthentication no_ and remove the **#** before _ChallengeResponseAuthentication yes_
* Remove **#** from _ClientAliveInterval_ and _ClientAliveCountMax_, changing their values to **120** and **2**<br />
* Add the following line:
```
AuthenticationMethods keyboard-interactive
```
```
[root@localhost ~]# systemctl restart sshd
[root@localhost ~]# vi /var/www/html/index.html
```
Add text to the home page of the web server

## Multi-Factor Authentication
```
[josh@web01 ~]# yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
[josh@web01 ~]# yum -y install google-authenticator
[josh@web01 ~]# google-authenticator
```
1. y
2. y (Google Authenticator portion)
3. y
4. n
5. y
```
[root@localhost ~]# vi /etc/pam.d/sshd
```
Add this line to the bottom of the file:
```
auth required pam_google_authenticator.so
```
```
[root@localhost ~]# systemctl restart sshd
```