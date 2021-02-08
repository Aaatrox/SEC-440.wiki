Before starting anything, power down all VMs and change their network adapters to the correct network:
* vyos1 Adapter 1 - WAN
* vyos1 Adapter 2 - LAN
* vyos2 Adapter 1 - WAN
* vyos2 Adapter 2 - LAN
* web01 - LAN
* xubuntu-lan - LAN
* xubuntu-wan - WAN

## vyOS Configuration
### vyos1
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
vyos@vyos# set nat source rule 20 description "HTTP-to-WEB01"
vyos@vyos# set nat source rule 20 inbound-interface eth0
vyos@vyos# set nat source rule 20 translation address 10.0.5.100
vyos@vyos# set nat source rule 20 destination port 80
vyos@vyos# set nat source rule 20 protocol tcp
vyos@vyos# set nat source rule 30 description "SSH-to-WEB01"
vyos@vyos# set nat source rule 30 inbound-interface eth0
vyos@vyos# set nat source rule 30 translation address 10.0.5.100
vyos@vyos# set nat source rule 30 destination port 22
vyos@vyos# set nat source rule 30 protocol tcp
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

### vyos2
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
vyos@vyos# set nat source rule 20 description "HTTP-to-WEB01"
vyos@vyos# set nat source rule 20 inbound-interface eth0
vyos@vyos# set nat source rule 20 translation address 10.0.5.100
vyos@vyos# set nat source rule 20 destination port 80
vyos@vyos# set nat source rule 20 protocol tcp
vyos@vyos# set nat source rule 30 description "SSH-to-WEB01"
vyos@vyos# set nat source rule 30 inbound-interface eth0
vyos@vyos# set nat source rule 30 translation address 10.0.5.100
vyos@vyos# set nat source rule 30 destination port 22
vyos@vyos# set nat source rule 30 protocol tcp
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