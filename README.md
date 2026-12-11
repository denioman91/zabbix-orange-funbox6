# Orange FunBox 6 by HTTP

[Polska wersja dokumentacji](README.pl.md)

A community-developed Zabbix template for monitoring the Orange FunBox 6 router using its internal SAH JSON API.

**Current version:** 1.1  
**Zabbix compatibility:** 7.0 LTS  
**License:** MIT

## Features

- Automatic Ethernet port discovery (LLD).
- Current Ethernet link speed monitoring.
- Maximum supported link speed monitoring.
- Connection status monitoring.
- Duplex mode monitoring.
- Reduced link speed detection.
- API availability monitoring.
- Automatic API session login and logout.
- Optimized database storage.
- No SNMP or additional agent required on the router.

## Requirements

- Orange FunBox 6 router.
- Zabbix 7.0 LTS.
- Network access from the Zabbix server to the router.
- FunBox administrator credentials.

## Installation

1. Download `zabbix_template_orange_funbox6_v1.1.yaml`.
2. Open the Zabbix web interface.
3. Navigate to **Data collection → Templates**.
4. Click **Import** and select the downloaded YAML file.
5. Create a host for your FunBox router.
6. Link the **Orange FunBox 6 by HTTP** template to the host.
7. Configure the host macros listed below.
8. Wait for automatic Ethernet port discovery.

## Configuration

Configure the following macros at the host level:

| Macro | Default value | Description |
|---|---|---|
| `{$FUNBOX.URL}` | `http://192.168.1.1/ws` | Router API endpoint |
| `{$FUNBOX.USER}` | `admin` | Administrator username |
| `{$FUNBOX.PASSWORD}` | Not set | Administrator password (Secret text) |

Adjust the API URL if your router uses a different local IP address.

## Monitored metrics

| Metric | Description |
|---|---|
| Current link speed | Negotiated Ethernet speed in Mbps |
| Maximum link speed | Maximum supported Ethernet speed |
| Link status | Connected or Disconnected |
| Duplex mode | Current Ethernet duplex mode |
| API availability | Successful API data collection |

## Triggers

### Reduced link speed

Severity: Warning

Triggered when an active Ethernet connection negotiates a speed below the maximum supported by the port.

Disconnected ports do not generate reduced link speed alerts.

### API unavailable

Severity: Warning

Triggered when no successful API data collection has occurred for five minutes.

## Storage optimization

The router is polled every minute using a single master item.

Ethernet metrics are stored when their values change or once per hour if they remain unchanged.

- History retention: 3 days.
- Link speed trends: 30 days.
- Raw API response storage: disabled.

These settings reduce unnecessary database writes and make the template suitable for resource-constrained monitoring environments.

## Security

- The administrator password is configured using a Secret text macro.
- No credentials are included in the exported template.
- API sessions are explicitly closed after data collection.
- HTTP communication is unencrypted.
- Use this template only within a trusted local network.
- Never expose the router management API directly to the Internet.

## Tested environment

- Orange FunBox 6.
- Zabbix 7.0 LTS.
- Fedora Linux 43.
- Podman container deployment.
- Intel NUC.

## Known limitations

- The template uses an internal router API that may change with firmware updates.
- Compatibility with other FunBox models has not been tested.
- Compatibility with other Zabbix versions has not been verified.
- Import into a separate Zabbix installation has not yet been tested.
- Internet connection statistics, Wi-Fi metrics and optical signal parameters are not currently monitored.
- Reduced link speed alerts may also occur when a connected device intentionally supports a lower Ethernet speed.

## Changelog

### v1.1

- Corrected API session logout using the X-Sah-Logout authorization header.
- Optimized Ethernet metric storage.
- Initial public release.

## Contributing

Bug reports, feature requests and pull requests are welcome.

When reporting an issue, please include your FunBox firmware version and Zabbix version. Never include passwords, session tokens or other sensitive information.

## Disclaimer

This is an independent community project. It is not affiliated with or officially supported by Orange or Zabbix.

## License

Released under the MIT License. See the [LICENSE](LICENSE) file for details.
