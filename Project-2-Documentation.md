# Creating OPT Network

Add a new network adapter on both vyOS VMs, set them to the OPT network, and reboot them.

## vyOS1
```
vyos@vyos1:~$ configure
vyos@vyos1# set interfaces ethernet eth2 description "OPT"
vyos@vyos1# set interfaces ethernet eth2 address 10.0.6.2/24
vyos@vyos1# set service dns forwarding listen-address 10.0.6.2
vyos@vyos1# set service dns forwarding allow-from 10.0.6.0/24
vyos@vyos1# set nat source rule 20 description "OPT-to-WAN"
vyos@vyos1# set nat source rule 20 outbound-interface eth0
vyos@vyos1# set nat source rule 20 source address 10.0.6.0/24
vyos@vyos1# set nat source rule 20 translation address masquerade
vyos@vyos1# set high-availability vrrp group optgroup13 interface eth2
vyos@vyos1# set high-availability vrrp group optgroup13 virtual-address 10.0.6.1/24
vyos@vyos1# set high-availability vrrp group optgroup13 vrid 20
vyos@vyos1# set high-availability vrrp group optgroup13 priority 255
vyos@vyos1# set high-availability vrrp group optgroup13 no-preempt
vyos@vyos1# commit
vyos@vyos1# save
```

## vyOS2
```
vyos@vyos2:~$ configure
vyos@vyos2# set interfaces ethernet eth2 description "OPT"
vyos@vyos2# set interfaces ethernet eth2 address 10.0.6.3/24
vyos@vyos2# set service dns forwarding listen-address 10.0.6.3
vyos@vyos2# set service dns forwarding allow-from 10.0.6.0/24
vyos@vyos2# set nat source rule 20 description "OPT-to-WAN"
vyos@vyos2# set nat source rule 20 outbound-interface eth0
vyos@vyos2# set nat source rule 20 source address 10.0.6.0/24
vyos@vyos2# set nat source rule 20 translation address masquerade
vyos@vyos2# set high-availability vrrp group optgroup13 interface eth2
vyos@vyos2# set high-availability vrrp group optgroup13 virtual-address 10.0.6.1/24
vyos@vyos2# set high-availability vrrp group optgroup13 vrid 20
vyos@vyos2# set high-availability vrrp group optgroup13 priority 254
vyos@vyos2# set high-availability vrrp group optgroup13 no-preempt
vyos@vyos2# commit
vyos@vyos2# save
```

# Web02 Configuration

|Username|Password        |
|--------|----------------|
|root    |(Champ Password)|

Before starting the VM, connect the network adapter to the LAN network.<br />
Boot up the VM, login, and create a named sudo user
```
[root@localhost ~]# nmtui
```
* Hostname - web02
* IP Address - 10.0.5.101/24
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
```
[root@localhost ~]# systemctl restart sshd
[root@localhost ~]# vi /var/www/html/index.html
```
Add text to the home page of the web server