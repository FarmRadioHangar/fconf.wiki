If you are in arch linux, the systemd unit file shipped with create_ap will need to be modified to support multiple interfaces.

You need to make the following changes

## --config=filename.json
generates  `/etc/create_ap-{{Interface}}.conf` file where `Interface` is the access point interface. This file is used by [create_ap](https://github.com/oblique/create_ap) tool to setup access point.

We are using the lastest version of `create_ap` tool. 



## --enable
run:
```
systemctl start create_ap@{{Interface}}
systemctl enable create_ap@{{Interface}}
```

## --disable
run:
```
systemctl stop create_ap@{{Interface}}
systemctl disable create_ap@{{Interface}}
```

## --remove
run:
```
systemctl stop create_ap@{{Interface}}
systemctl disable create_ap@{{Interface}}
rm /etc/create_ap-{{Interface}}.conf
ip addr flush {{Interface}}
rm /etc/fconf/access-point@{{Intreface}}.json
```