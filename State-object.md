```
{
    interfaces: {
        [name]: {
            type: "ethernet" | "wi-fi" | "4g" | "3g" | null, // system generated
            enabled: true | false,
            settings: {},
            status: {}
        } 
    }
}
```

```
{
    networks: {
        ethernet: {},
        3g-data: {} | 4g-ndis: {},
        wifi-ap: {} | wifi-client: {}
    }
    channels: {
        voice-modem: {},
        sip: {}
    }
}
```
```
ethernet: {
    inerface: String; // "eth0"
    static: {},
    dhcp: true | false,
    dns-servers: [] // optional if dhcp is true
}

wifi-client: {
    interface: String, // "wlan0"
    static: {},
    dhcp: true | false,
    dns-servers: [],
    ssid: String,
    password: String
}

static: {
    ip: String, //  xxx.xxx.xxx.xxx/xx
    gateway: String // not used if dhcp is true
}

wifi-ap: {
    interface: String, // default: "wlan0", WIFI_IFACE
    hidden: true | false, // default: false, HIDDEN
    channel: Number, // default: "default", CHANNEL
    ssid: String, // SSID
    passphrase: String, // PASSPHRASE
    gateway: String, // default: "192.168.12.1", GATEWAY
    share_interface: String, // default: "eth0", INTERNET_IFACE + SHARE_METHOD=nat/none
}
```