## config=filename
create configuration in `/etc/systemd/network/fconf-wireless.network`
## enable
```
systemctl start wpa_supplicant@wlan0
systemctl enable wpa_supplicant@wlan0
systemctl restart systemd-network
```
## disable
```
systemctl disable wpa_supplicant@wlan0
systemctl stop wpa_supplicant@wlan0
```
## remove
```
systemctl disable wpa_supplicant@wlan0
systemctl stop wpa_supplicant@wlan0
rm /etc/systemd/network/fconf-wireless.network
systemctl restart systemd-networkd
```