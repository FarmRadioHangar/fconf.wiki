## config=filename
`cat filename > /etc/systemd/network/fconf-wired.network` # create configuration file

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
`rm /etc/systemd/network/fconf-wired.network` # remove configuration file 
```
systemctl restart systemd-networkd
```
 
