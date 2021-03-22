# Creating OPT Network (& Proxy Routes)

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
vyos@vyos1# set nat destination rule 10 description "HTTP-to-HA"
vyos@vyos1# set nat destination rule 10 translation address 10.0.6.10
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
vyos@vyos2# set nat destination rule 10 description "HTTP-to-HA"
vyos@vyos2# set nat destination rule 10 translation address 10.0.6.10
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

Before starting the VM, connect the network adapter to the LAN network<br />
Boot up the VM, login, and create a named sudo user
```
[josh@localhost ~]# sudo nmtui
```
* Hostname - web02
* IP Address - 10.0.5.101/24
* Gateway Address - 10.0.5.1
* DNS Addresses - 10.0.5.1, 10.0.5.2, 10.0.5.3
```
[josh@localhost ~]# sudo -i
[root@web02 ~]# systemctl restart network
[root@web02 ~]# yum -y update
[root@web02 ~]# yum -y install openssh-server openssh-clients
[root@web02 ~]# yum -y install httpd
[root@web02 ~]# systemctl start httpd
[root@web02 ~]# systemctl enable httpd
[root@web02 ~]# systemctl start sshd
[root@web02 ~]# systemctl enable sshd
[root@web02 ~]# firewall-cmd --zone=public --add-port=80/tcp --permanent
[root@web02 ~]# firewall-cmd --zone=public --add-port=22/tcp --permanent
[root@web02 ~]# firewall-cmd --reload
[root@web02 ~]# vi /etc/ssh/sshd_config
```
* Change _PermitRootLogin_ to **no**
* Put a # before _ChallengeResponseAuthentication no_ and remove the _#_ before _ChallengeResponseAuthentication yes_
* Remove _#_ from _ClientAliveInterval_ and _ClientAliveCountMax_, changing their values to **120** and **2**
* Add the following line:
```
AuthenticationMethods keyboard-interactive
```
```
[root@web02 ~]# systemctl restart sshd
[root@web02 ~]# vi /var/www/html/index.html
```
Add text to the home page of the web server
```
[root@web02 ~]# systemctl restart httpd
[root@web02 ~]# yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
[root@web02 ~]# yum -y install google-authenticator
[root@web02 ~]# google-authenticator
```
1. y
2. y
3. y
4. n
5. y
```
[root@web02 ~]# vi /etc/pam.d/sshd
```
Add the following line:
```
auth required pam_google_authenticator.so
```
```
[root@web02 ~]# systemctl restart sshd
```

# Proxies 

## HA1 Configuration

|Username |Password        |
|---------|----------------|
|champuser|(Champ Password)|

Prior to booting the VM, change the network adapter to the OPT network<br />
Boot up the VM, login, and create a named sudo user
```
josh@ubuntu:~$ sudo hostnamectl set-hostname ha1
josh@ha1:~$ sudo vim /etc/netplan/00-installer-config.yaml
```
```
network:
  version: 2
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.0.6.11/24
      gateway4: 10.0.6.1
      nameservers:
        addresses:
          - 10.0.6.1
          - 10.0.6.2
          - 10.0.6.3
```
```
josh@ha1:~$ sudo netplan apply
josh@ha1:~$ sudo apt-get update
josh@ha1:~$ sudo apt-get install haproxy keepalived -y
josh@ha1:~$ sudo vim /etc/haproxy/haproxy.cfg
```
Add the following lines to the bottom of the file:
```
frontend front-end
        bind 10.0.6.10:80
        stats uri /haproxy?stats
        default_backend back-end

backend back-end
        balance roundrobin
        server web01 10.0.5.100:80 check
        server web02 10.0.5.101:80 check
```
```
josh@ha1:~$ sudo vim /etc/keepalived/keepalived.conf
```
Create **keepalived.conf** and add the following lines:
```
global_defs {
   smtp_server localhost
   smtp_connect_timeout 30
}

vrrp_instance ha-proxy {
    state MASTER
    interface ens160
    virtual_router_id 101
    priority 101
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass (school pass)
    }
    virtual_ipaddress {
         10.0.6.10/24
    }
}
```
```
josh@ha1:~$ sudo service haproxy start
josh@ha1:~$ sudo service keepalived start
```

## HA2 Configuration

|Username |Password        |
|---------|----------------|
|champuser|(Champ Password)|

Prior to booting the VM, change the network adapter to the OPT network<br />
Boot up the VM, login, and create a named sudo user
```
josh@ubuntu:~$ sudo hostnamectl set-hostname ha2
josh@ha2:~$ sudo vim /etc/netplan/00-installer-config.yaml
```
```
network:
  version: 2
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.0.6.12/24
      gateway4: 10.0.6.1
      nameservers:
        addresses:
          - 10.0.6.1
          - 10.0.6.2
          - 10.0.6.3
```
```
josh@ha2:~$ sudo netplan apply
josh@ha2:~$ sudo apt-get update
josh@ha2:~$ sudo apt-get install haproxy keepalived -y
josh@ha2:~$ sudo vim /etc/haproxy/haproxy.cfg
```
Add the following lines to the bottom of the file:
```
frontend front-end
        bind 10.0.6.10:80
        stats uri /haproxy?stats
        default_backend back-end

backend back-end
        balance roundrobin
        server web01 10.0.5.100:80 check
        server web02 10.0.5.101:80 check
```
```
josh@ha2:~$ sudo vim /etc/keepalived/keepalived.conf
```
Create **keepalived.conf** and add the following lines:
```
global_defs {
   smtp_server localhost
   smtp_connect_timeout 30
}

vrrp_instance ha-proxy {
    state MASTER
    interface ens160
    virtual_router_id 101
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass (school pass)
    }
    virtual_ipaddress {
         10.0.6.10/24
    }
}
```
```
josh@ha2:~$ sudo service haproxy start
josh@ha2:~$ sudo service keepalived start
```