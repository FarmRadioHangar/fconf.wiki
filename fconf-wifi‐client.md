## --config=filename.json
create configuration in `/etc/systemd/network/fconf-wireless.network`
## --enable
```
systemctl restart wpa_supplicant@wlan0
systemctl enable wpa_supplicant@wlan0
systemctl restart systemd-network
```
## --disable
```
systemctl disable wpa_supplicant@wlan0
systemctl stop wpa_supplicant@wlan0
```
## --remove
assume `--disable`
```
rm /etc/systemd/network/fconf-wireless.network
rm /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
systemctl restart systemd-networkd
```