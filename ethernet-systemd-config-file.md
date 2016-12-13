* static

```
[Match]
Name=eth0

[Network]                                                                                                                                    
Address=192.168.1.8/24
Gateway=192.168.1.1
```
* dhcp
```
[Match]                                                                                                                                      
Name=eth0 

[Network]                                                                                                                                    
DHCP=ipv4
```
configuration is reloaded with `systemctl restart systemd-networkd`
