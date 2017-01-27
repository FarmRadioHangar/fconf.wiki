**This command is used to configure 3G modem via RAS interface**

## --config=filename.json
create `/etc/fconf/3g-ras@{IMEI}`

```
{
    "imei": "3599812730120939",
    "imsi": "6452452452452435",
    "apn": "internet",
    "dial": "*99#",
    "username": null,
    "password": null,
    "defaultGateway": false
}
```

create `/etc/fconf-wvdial.conf` 
```
[Dialer Defaults]
Init2 = ATQ0 V1 E1 S0=0 &C1 &D2
Modem Type = USB Modem
; Phone = <Target Phone Number>
Phone = {dial}
ISDN = 0
; Username = <Your Login Name>, 0 if not specified
Username = 0
; Password = <Your Password>, 0 if not specified
Password = 0
Init1 = ATZ
; modem command port (by IMSI)
Modem = /dev/{imsi}.imsi
Baud = 115200
; set APN
Init3 = AT+CGDCONT=1,"IP","{apn}"
Stupid Mode = 1
```

## --enable

run:
```
systemctl restart wvdial
systemctl enable wvdial
```

## --disable

run:
```
systemctl stop wvdial
systemctl disable wvdial
```

## --remove
assume running **--disable**

run:
```
rm /etc/fconf/3g-ras@{IMEI}.json
rm /etc/fconf-wvdial.conf
```