## config=filename
create configuration in `/etc/systemd/network/fconf-wired.network`

## enable
```
ip link set up dev eth0
systemctl restart systemd-networkd
```
## disable
```
ip link set down dev eth0
```
## remove
```
rm /etc/systemd/network/fconf-wired.network
systemctl restart systemd-networkd
```
