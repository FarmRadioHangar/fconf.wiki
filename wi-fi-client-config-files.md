* /etc/systemd/network/wireless.network
```
[Match]
Name=wlan0
...
```
this file has the same structure as [wired.network](https://github.com/FarmRadioHangar/fconf/wiki/ethernet-systemd-config-file)

* /etc/wpa_supplicant/fconf.conf

this file is created by joining the line `ctrl_interface=/run/wpa_supplicant_fconf` and the output of command `/usr/bin/wpa_passphrase username password`

* /etc/systemd/system/wpa_supplicant@wlan0.service

symlink to → `/usr/lib/systemd/system/wpa_supplicant@.service` (this is created with `systemctl enable wpa_supplicant@wlan0`

* /usr/lib/systemd/system/wpa_supplicant@.service
```
[Unit]                                                                                                                                       
Description=WPA supplicant daemon (interface-specific version)                                                                               
Requires=sys-subsystem-net-devices-%i.device                                                                                                 
After=sys-subsystem-net-devices-%i.device                                                                                                    
Before=network.target                                                                                                                        
Wants=network.target                                                                                                                         
                                                                                                                                             
# NetworkManager users will probably want the dbus version instead.                                                                          
                                                                                                                                             
[Service]                                                                                                                                    
Type=simple                                                                                                                                  
ExecStart=/usr/bin/wpa_supplicant -c/etc/wpa_supplicant/wpa_supplicant-%I.conf -i%I                                                          
                                                                                                                                             
[Install]                                                                                                                                    
Alias=multi-user.target.wants/wpa_supplicant@%i.service           
```

this file is provided by default in arch linux