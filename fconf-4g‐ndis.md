**This command is used to configure LTE modem via NDIS interface**

Description of the actions executed by specifying flags (if interface name is eth1):


## --config=filename.json
create state file in `/etc/fconf/4g-ndis@eth1.json`

## --enable
create configuration in `/etc/systemd/network/fconf-4g-eth1.network`, e.g:
```
[Match]
Name=eth1

[Network]
DHCP=ipv4
```

__note__: You can combine this flag with `--config`, which will configure the network then enable it.

run:
```
ip link set up dev eth1
systemctl restart systemd-networkd
```
## --disable
run:
```
ip addr flush dev eth1
rm /etc/systemd/network/fconf-4g-eth1.network
systemctl restart systemd-networkd
```
note: this flag can't be used together with **--config**
 
## --remove
assume running --disable

run:
```
systemctl restart systemd-networkd
rm /etc/fconf/4g-ndis@eth1.json
```