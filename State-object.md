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
	username: String,
	password: String
}

static: {
	ip: String, //  xxx.xxx.xxx.xxx/xx
	gateway: String // not used if dhcp is true
}

wifi-ap: {
	ssid: String,
	ip: String, // e.g. "192.168.12.1/24"
	username: String,
	password: String
}
```