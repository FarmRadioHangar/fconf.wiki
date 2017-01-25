## config=filename
create configuration in `/etc/systemd/network/fconf-4g.network`
```
[Match]
Name=eth1

[Network]
DHCP=ipv4
```

## enable
```
ip link set up dev eth1
systemctl restart systemd-networkd
```
## disable
```
ip link set down dev eth1
rm /etc/systemd/network/fconf-4g-eth1.network
```
## remove
```
rm /etc/fconf/4g-ndis@eth1.network
systemctl restart systemd-networkd
```