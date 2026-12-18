# Orange FunBox 6 by HTTP

[Polska wersja dokumentacji](README.pl.md)

A community-developed Zabbix template for monitoring the Orange FunBox 6 router using its internal SAH JSON API.

**Current version:** 1.2.1  
**Template export format:** Zabbix 7.0; v1.2.1 script tested on Zabbix 8.0.0 (see Validation).  
**License:** MIT

## Features

### Ethernet monitoring

- Automatic Ethernet port discovery (LLD).
- Current Ethernet link speed monitoring.
- Maximum supported link speed monitoring.
- Connection status monitoring.
- Duplex mode monitoring.
- Reduced link speed detection.

### WAN Speedtest

- Automatic router-side Internet speed testing.
- Download and upload speed monitoring.
- Separate download and upload latency metrics.
- Configurable expected connection speeds.
- Configurable performance thresholds.
- Fresh result validation using measurement timestamps.
- Protection against starting a test when another test is already detected as running.
- Speed and latency graphs.

### GPON monitoring

- Optical RX and TX power monitoring.
- ONT temperature monitoring.
- ONT voltage and bias current monitoring.
- GPON connection state monitoring.
- Downstream and upstream link rates.
- Rogue ONU status and counter monitoring.
- Active ONT firmware version detection.
- Configurable optical power and temperature thresholds.
- Optical power and ONT temperature graphs.

### General features

- Configurable data collection intervals.
- Independent Ethernet, GPON and Speedtest data availability monitoring.
- Automatic API session login and logout.
- Optimized database storage.
- No SNMP or additional agent required on the router.

## Requirements

- Orange FunBox 6 router.
- Zabbix 7.0 LTS (v1.2 baseline).
- Network access from the Zabbix server to the router.
- FunBox administrator credentials.
- An active GPON connection for optical monitoring.

## Installation

1. Download `zabbix_template_orange_funbox6_v1.2.1.yaml`.
2. Open the Zabbix web interface.
3. Navigate to **Data collection → Templates**.
4. Click **Import** and select the downloaded YAML file.
5. Create a host for your FunBox router.
6. Link the **Orange FunBox 6 by HTTP** template to the host.
7. Configure the required host macros listed below.
8. Adjust the expected Internet connection speeds to match your subscription.
9. Wait for automatic Ethernet port discovery and initial data collection.
10. Verify the collected metrics under **Monitoring → Latest data**.

## Upgrading from v1.1 or v1.2

1. Back up your Zabbix configuration and database.
2. Download the v1.2.1 YAML file.
3. Navigate to **Data collection → Templates → Import**.
4. Select the new YAML file.
5. Enable **Create new** and **Update existing**.
6. Leave **Delete missing** disabled.
7. Review the proposed changes and confirm the import.
8. Verify your existing host macros and administrator credentials.
9. Verify the Speedtest and GPON macros and override the router URL at host level if needed.
10. Verify that data collection is working correctly.

Do not delete the existing template before upgrading.

Version 1.2 retains the existing Ethernet item keys and discovery configuration. An in-place template upgrade from v1.1 to v1.2 has been successfully tested on a separate Zabbix 7.0 LTS installation.

Preservation of existing historical data and customized host macro values has not been independently tested during the upgrade.

## Configuration

Configure or override the following macros at the host level.

### API connection

| Macro | Default value | Description |
|---|---|---|
| `{$FUNBOX.URL}` | `http://192.168.1.1/ws` | Router API endpoint |
| `{$FUNBOX.USER}` | `admin` | Administrator username |
| `{$FUNBOX.PASSWORD}` | Not set | Administrator password (Secret text) |

Adjust the API URL if your router uses a different local IP address.

### Ethernet

| Macro | Default value | Description |
|---|---|---|
| `{$FUNBOX.ETHERNET.INTERVAL}` | `15m` | Ethernet data collection interval |
| `{$FUNBOX.ETHERNET.NODATA}` | `45m` | Maximum allowed time without Ethernet data |

### WAN Speedtest

| Macro | Default value | Description |
|---|---|---|
| `{$FUNBOX.SPEEDTEST.INTERVAL}` | `1h` | WAN Speedtest execution interval |
| `{$FUNBOX.SPEEDTEST.NODATA}` | `3h` | Maximum allowed time without fresh results |
| `{$FUNBOX.SPEEDTEST.DOWNLOAD.EXPECTED}` | `600` | Expected download speed in Mbps |
| `{$FUNBOX.SPEEDTEST.UPLOAD.EXPECTED}` | `100` | Expected upload speed in Mbps |
| `{$FUNBOX.SPEEDTEST.THRESHOLD}` | `80` | Minimum acceptable speed as a percentage of expected speed |

The default expected speeds represent a 600/100 Mbps Internet connection. Adjust these values to match your subscription.

For example, with the default configuration, a warning is generated when download speed falls below 480 Mbps or upload speed falls below 80 Mbps.

Speedtests generate network traffic and may temporarily affect Internet connection performance. Adjust the execution interval according to your requirements.

### GPON

| Macro | Default value | Description |
|---|---|---|
| `{$FUNBOX.GPON.INTERVAL}` | `15m` | GPON data collection interval |
| `{$FUNBOX.GPON.NODATA}` | `45m` | Maximum allowed time without GPON data |
| `{$FUNBOX.GPON.RX.MIN.WARN}` | `-25` | Low optical RX power warning threshold in dBm |
| `{$FUNBOX.GPON.RX.MIN.CRIT}` | `-27` | Critical optical RX power threshold in dBm |
| `{$FUNBOX.GPON.TEMP.MAX}` | `70` | Maximum acceptable ONT temperature in °C |

The default GPON thresholds are indicative monitoring values, not officially verified manufacturer limits. Adjust them according to your optical network requirements.

The critical RX threshold should be lower than the warning threshold.

When changing collection intervals, adjust the corresponding data availability thresholds accordingly. The default configuration allows three collection intervals before reporting missing data.

## Monitored metrics

### Ethernet

| Metric | Description |
|---|---|
| Current link speed | Negotiated Ethernet speed in Mbps |
| Maximum link speed | Maximum supported Ethernet speed |
| Link status | Connected or Disconnected |
| Duplex mode | Current Ethernet duplex mode |
| API availability | Successful Ethernet API data collection |

### WAN Speedtest

| Metric | Unit |
|---|---|
| Download speed | Mbps |
| Upload speed | Mbps |
| Download latency | ms |
| Upload latency | ms |

Latency values are obtained directly from the router's Speedtest API. They are not equivalent to ICMP ping measurements.

### GPON

| Metric | Unit or format |
|---|---|
| Optical RX power | dBm |
| Optical TX power | dBm |
| ONT temperature | °C |
| ONT voltage | V |
| ONT bias current | mA |
| Connection state | Text |
| Rogue ONU status | Boolean (0/1) |
| Rogue ONU count | Counter |
| Downstream link rate | Mbps |
| Upstream link rate | Mbps |
| Active ONT firmware version | Text |
| GPON data availability | Successful GPON data collection |

GPON link rates represent optical connection parameters reported by the router, not the actual Internet subscription speed.

## Triggers

### Ethernet

| Trigger | Severity | Condition |
|---|---|---|
| Reduced link speed | Warning | Active Ethernet link speed below the maximum supported by the port |
| API unavailable | Warning | No successful Ethernet data collection for 45 minutes by default |

Disconnected ports do not generate reduced link speed alerts.

### WAN Speedtest

| Trigger | Severity | Condition |
|---|---|---|
| Low download speed | Warning | Download speed below the configured percentage of expected speed |
| Low upload speed | Warning | Upload speed below the configured percentage of expected speed |
| No recent speedtest results | Warning | No fresh download result for 3 hours by default |

### GPON

| Trigger | Severity | Condition |
|---|---|---|
| GPON low optical RX power | Warning | RX power below -25 dBm and at or above -27 dBm by default |
| GPON critical optical RX power | High | RX power below -27 dBm by default |
| GPON high ONT temperature | Warning | ONT temperature above 70°C by default |
| GPON connection not operational | High | Connection state different from `O5_Operation` |
| GPON rogue ONU detected | Warning | Rogue ONU status is active |
| GPON data unavailable | Warning | No successful GPON data collection for 45 minutes by default |

The optical RX warning and critical conditions are mutually exclusive.

## Graphs

Version 1.2 includes four predefined graphs:

- FunBox: WAN speedtest
- FunBox: WAN speedtest latency
- FunBox: GPON optical power
- FunBox: GPON ONT temperature

## Storage optimization

The template uses three independent master items with dependent metrics.

| Module | Default collection interval |
|---|---|
| Ethernet | 15 minutes |
| GPON | 15 minutes |
| WAN Speedtest | 1 hour |

Ethernet and most GPON metrics are stored when their values change or once per hour if they remain unchanged.

Speedtest results and data availability metrics are stored after each successful collection.

- Standard history retention: 3 days.
- Selected numeric metric trends: 30 days.
- ONT firmware version history: 30 days.
- ONT firmware version heartbeat: 1 day.
- Raw API response storage: disabled.

These settings reduce unnecessary API sessions and database writes, making the template suitable for resource-constrained monitoring environments.

Actual retention may also depend on global Zabbix housekeeping settings.

## Security

- The administrator password is configured using a Secret text macro.
- No credentials are included in the exported template.
- API session logout is attempted after data collection, including when script errors occur.
- Secret text macros conceal passwords in the Zabbix interface but should not be considered encrypted secret storage.
- HTTP communication is unencrypted.
- Use this template only within a trusted local network.
- Never expose the router management API directly to the Internet.

## Tested environment (v1.2 baseline)

- Orange FunBox 6 with an active GPON connection.
- Zabbix 7.0 LTS.
- Fedora Linux 43.
- Podman container deployment.
- PostgreSQL 16.
- Intel NUC.

### Validation

| Test | Result |
|---|---|
| Ethernet monitoring and discovery | Passed |
| Router-side Speedtest data collection | Passed |
| GPON data collection | Passed |
| Overnight monitoring stability | Passed |
| Configurable 15-minute collection intervals | Passed |
| Clean import into a separate Zabbix installation | Passed |
| Imported template completeness | Passed |
| Repeated import without changes | Passed |
| In-place template upgrade from v1.1 to v1.2 | Passed |
| Simulated Speedtest script scenarios | 6/6 passed |

Simulated Speedtest scenarios include:

- First execution without previous results.
- Normal execution.
- Stale result rejection.
- API error handling.
- Timeout handling.
- Detection of an already running Speedtest.

### v1.2.1 validation (2026-12-18)

- Corrected Speedtest script verified on Orange FunBox 6 with Zabbix 8.0.0, Fedora 44, Podman and PostgreSQL 16: one manual and two automatic measurements succeeded; all five Speedtest items received data and no host items were unsupported.
- Nine mocked JavaScript regression scenarios passed: zero entries, empty placeholder (numeric and string zeros), normal results, malformed previous record, stale results, API failure, timeout and an already running test.
- The publication file uses the original 7.0 export format and preserves all 43 UUIDs, item keys and original settings apart from the Speedtest script. The script is identical to the validated production export.
- A clean import or upgrade of the v1.2.1 YAML on Zabbix 7.0 LTS or 8.0 has not been tested. The earlier v1.2 validation remains historical.

## Known limitations

- The template uses an internal router API that may change with firmware updates.
- Compatibility with other FunBox models has not been tested.
- Compatibility beyond the environments and tests documented above has not been established.
- Speedtest latency units and some GPON unit conversions are inferred from API values and router interface observations rather than official API documentation.
- The empty placeholder result reported by a physical FunBox was tested successfully on Zabbix 8.0.0. A zero-entry response was tested only in simulation.
- Simultaneous Speedtest requests may still introduce race conditions.
- Not all alarm conditions have been reproduced on physical hardware.
- Historical data preservation during template upgrades has not been independently tested.
- Short-lived Ethernet or GPON events may be missed between collection intervals.
- Reduced link speed alerts may occur when a connected device intentionally supports a lower Ethernet speed.
- WAN traffic counters, system uptime, public IP monitoring, Wi-Fi metrics and connected device discovery are not currently supported.
- GPON monitoring requires the corresponding optical diagnostics to be available through the router API.

## Changelog

### v1.2.1

- Fixed Speedtest failing with `Invalid previous timestamp: Downstream` when the router reports a placeholder result despite a nonzero result count.
- Accept the observed uninitialized record as an empty baseline while retaining invalid-timestamp and stale-result checks.
- Preserve the original Zabbix 7.0 export structure, UUIDs, macros, intervals and graphs.
- Document physical and simulated validation and remaining import-test limitations.

### v1.2

- Added automatic router-side WAN Speedtest monitoring.
- Added download and upload speed and latency metrics.
- Added fresh Speedtest result validation.
- Added configurable Internet performance thresholds.
- Added GPON optical and ONT diagnostic monitoring.
- Added active ONT firmware version detection.
- Added GPON health and availability triggers.
- Added four predefined graphs.
- Added configurable collection intervals and data availability thresholds.
- Changed default Ethernet collection interval from 1 minute to 15 minutes.
- Optimized API session frequency and database storage.
- Successfully tested clean installation, repeated import and upgrade from v1.1.
- Expanded English and Polish documentation.

### v1.1

- Corrected API session logout using the X-Sah-Logout authorization header.
- Optimized Ethernet metric storage.
- Initial public release.

## Contributing

Bug reports, feature requests and pull requests are welcome.

When reporting an issue, please include your FunBox firmware version, Zabbix version and relevant error messages.

Never include passwords, session tokens or other sensitive information.

## Disclaimer

This is an independent community project. It is not affiliated with or officially supported by Orange or Zabbix.

The template relies on an undocumented internal router API and is provided without guarantees of compatibility with future firmware versions.

## License

Released under the MIT License. See the [LICENSE](LICENSE) file for details.
