## config=filename
create configuration in `/etc/systemd/network/fconf-wired-eth0.network`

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
rm /etc/systemd/network/fconf-wired-eth0.network
systemctl restart systemd-networkd
```
