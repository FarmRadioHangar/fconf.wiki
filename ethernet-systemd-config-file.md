This file lives in `/etc/systemd/network/fconf-wired-{{Interface}}.network` where `Interface` can be `eth0` etc

* static

```
[Match]
Name=eth0

[Network]
Address=192.168.1.8/24
Gateway=192.168.1.1
DNS=8.8.8.8
```
* dhcp
```
[Match]                                                                                                                                      
Name=eth0

[Network]
DHCP=ipv4
```
* combined (static + dhcp)
```
[Match]
Name=eth0

[Network]
Address=192.168.1.8/24
DHCP=ipv4
```
configuration is reloaded with `systemctl restart systemd-networkd`
