**This command is used to configure Wi-Fi client for WPA via wpa_supplicant**

Description of the actions executed by specifying flags (if interface name is wlan0):

## --config=filename.json
create state file in `/etc/fconf/wifi-client@wlan0.json`

## --enable
create configuration in `/etc/systemd/network/fconf-wireless-wlan0.network`

run:
```
ip link set up dev wlan0
systemctl restart wpa_supplicant@wlan0
systemctl enable wpa_supplicant@wlan0
systemctl restart systemd-network
```
## --disable

run:
```
systemctl disable wpa_supplicant@wlan0
systemctl stop wpa_supplicant@wlan0
ip addr flush dev wlan0
rm /etc/systemd/network/fconf-wireless-wlan0.network
systemctl restart systemd-networkd
```
## --remove
assume `--disable`

run:
```
rm /etc/fconf/wifi-client@wlan0.json
rm /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
systemctl restart systemd-networkd
```