## --config=filename.json
generates  `/etc/create_ap-{{Interface}}.conf` file where `Interface` is the access point interface. This file is used by [create_ap](https://github.com/oblique/create_ap) tool to setup access point.

## --enable
run:
```
systemctl start create_ap
systemctl enable create_ap
```

## --disable
run:
```
systemctl stop create_ap
systemctl disable create_ap
```

## --remove
run:
```
systemctl stop create_ap
systemctl disable create_ap
rm /etc/create_ap.conf
ip addr flush {{Interface}}
rm /etc/fconf/access-point@{{Intreface}}.json
```