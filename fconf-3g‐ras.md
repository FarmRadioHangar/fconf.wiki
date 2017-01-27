**This command is used to configure 3G modem via RAS interface**

## --config=filename.json

create /etc/wvdial.conf 
```
[Dialer Defaults]
Init2 = ATQ0 V1 E1 S0=0 &C1 &D2
Modem Type = USB Modem
; Phone = <Target Phone Number>
Phone = *99#
ISDN = 0
; Username = <Your Login Name>, 0 if not specified
Username = 0
; Password = <Your Password>, 0 if not specified
Password = 0
Init1 = ATZ
; modem command port (by IMSI)
Modem = /dev/640050941328957.imsi
Baud = 115200
; set APN
Init3 = AT+CGDCONT=1,"IP","internet"
Stupid Mode = 1
```

