## config=filename
create configuration in `/etc/systemd/network/fconf-4g.network`

## enable
```
ip link set up dev eth1
systemctl restart systemd-networkd
```
## disable
```
ip link set down dev eth1
```
## remove
```
rm /etc/systemd/network/fconf-4g.network
systemctl restart systemd-networkd
```