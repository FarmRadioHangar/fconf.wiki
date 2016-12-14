```
{
    networks: {
        ethernet: {},
        3g-data: {} | 4g-data: {},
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
    static: {},
    dhcp: true | false,
    dns-servers: [] // optional if dhcp is true
}

wifi-client: {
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
    ip: String, // e.g. "192.168.12.1/24"
    ssid: String,
    password: String,
    dhcp-server: { // optional
        start: String, // e.g. "192.168.12.2", must be in the configured IP network pool
        pool: Number // how many addresses in the dhcp pool
    }    
}
```