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
vyos@vyos# del interfaces ethernet eth0 address
vyos@vyos# set interfaces ethernet eth0 description "WAN"
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.23/24
vyos@vyos# set interfaces ethernet eth1 description "LAN"
vyos@vyos# set interfaces ethernet eth1 address 10.0.5.2/24
vyos@vyos# commit
vyos@vyos# save
```

### vyos2
|Username|Password|
|--------|--------|
|vyos|(Champ Password)|
```
vyos@vyos:~$ configure
vyos@vyos# del interfaces ethernet eth0 address
vyos@vyos# set interfaces ethernet eth0 description "WAN"
vyos@vyos# set interfaces ethernet eth0 address 10.0.17.63/24
vyos@vyos# set interfaces ethernet eth1 description "LAN"
vyos@vyos# set interfaces ethernet eth1 address 10.0.5.3/24
vyos@vyos# commit
vyos@vyos# save
```