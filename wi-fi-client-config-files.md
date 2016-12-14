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
```
```