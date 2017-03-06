```
[Unit]
Description=Create AP Service (interface-specific version)
Requires=sys-subsystem-net-devices-%i.device
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/create_ap --config /etc/create_ap-%I.conf
KillSignal=SIGINT
Restart=on-failure
RestartSec=5


[Install]
Alias=multi-user.target.wants/create_ap@%i.service
```
