If interface name is eth1:

## config=filename
create state file in `/etc/fconf/4g-ndis@eth1.json`
```
[Match]
Name=eth1

[Network]
DHCP=ipv4
```

## enable
create configuration in `/etc/systemd/network/fconf-4g-eth1.network`
```
systemctl restart systemd-networkd
```
## disable
```
ip link set down dev eth1
rm /etc/systemd/network/fconf-4g-eth1.network
systemctl restart systemd-networkd
```
## remove
assume --disable
```
rm /etc/fconf/4g-ndis@eth1.json
```