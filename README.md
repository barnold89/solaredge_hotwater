# SolarEdge Hot Water Controller

A custom Home Assistant integration for controlling and monitoring SolarEdge hot water heating elements (Heizstab) via the SolarEdge monitoring API.

## Features

- Monitor water temperature and active power consumption
- Control the heater operation mode (Auto / On / Off)
- Monitor the current power level (0–100%)
- View device status, schedule type, and auto-off reason
- Monitor PV surplus usage and communication status
- Configurable polling interval

## Requirements

- A SolarEdge account with access to the monitoring portal
- A SolarEdge site with a connected hot water controller (Load Device)
- Home Assistant 2026.3.2 or newer

## Installation

### Marketplace (recommended)

<!-- ha-marketplace:exclude-start -->
[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=barnold89&repository=solaredge_hotwater&category=integration)

<!-- ha-marketplace:exclude-end -->
1. Open the **Marketplace** in Home Assistant (2026.11 or newer).
2. Search for **SolarEdge Hot Water Controller** and install it.
3. Restart Home Assistant.

On Home Assistant versions before 2026.11, install it through HACS as a custom
repository of type **Integration**: `https://github.com/barnold89/solaredge_hotwater`.

<!-- ha-marketplace:exclude-start -->
### Manual

1. Download or clone this repository.
2. Copy the `custom_components/solaredge_hotwater` folder into your Home Assistant `custom_components` directory.
3. Restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Configuration

1. Go to **Settings** → **Devices & Services** → **Add Integration**.
2. Search for **SolarEdge Hot Water Controller**.
3. Enter your SolarEdge **username**, **password**, and **Site ID**.
4. If multiple compatible devices are found, select the one you want to control.

The integration will automatically discover your hot water controller and create all entities.

### Reconfigure

To move the water heater to another SolarEdge account, choose **Reconfigure**
from the integration's menu. Username and Site ID are prefilled; leave the
password empty to keep the stored one. The new login is checked against the
site before anything is saved, and the entities keep their history. The site
must still contain the configured water heater: switching to another site or
device is refused and needs a new setup.

### Options

After setup, you can adjust the polling interval via the integration's **Configure** button:

| Option | Default | Range |
|---|---|---|
| Polling interval (seconds) | 60 | 1 – 3600 |

Intervals below 10 seconds put load on the SolarEdge cloud and may get your
requests throttled. When you enter such an interval, the integration asks you to
confirm it before saving; you can save it or go back and choose another value.
Once a short interval is saved, changing it to another short one needs no new
confirmation.

A lost request does not blank the entities right away: up to three consecutive
failed polls keep the last known values, so a brief cloud or network hiccup does
not leave a gap in the history. Those values are stale for that time. Only once
an outage outlasts them do the entities become unavailable.

## Entities

| Entity | Type | Description |
|---|---|---|
| Operation Mode | `select` | Control operation mode (auto / on / off) |
| Water Temperature | `sensor` | Current measured water temperature (°C) |
| Active Power | `sensor` | Current power consumption (W) |
| Power Level | `sensor` | Current power level (%) |
| Rated Power | `sensor` | Device rated power (W) |
| Device Status | `sensor` | Current device status string |
| Schedule Type | `sensor` | Active schedule type |
| Auto Off Reason | `sensor` | Reason for automatic shutdown |
| Excess PV Enabled | `binary_sensor` | Whether PV surplus mode is active |
| Communication Status | `binary_sensor` | Whether the device is communicating |

## Finding your Site ID

Your Site ID is visible in the URL when you log in to the [SolarEdge monitoring portal](https://monitoring.solaredge.com):

```
https://monitoring.solaredge.com/one#/residential/dashboard?siteId=<SITE_ID>
```

<!-- ha-marketplace:exclude-start -->
## Contributing

Pull requests and issue reports are welcome at [github.com/barnold89/solaredge_hotwater](https://github.com/barnold89/solaredge_hotwater).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
<!-- ha-marketplace:exclude-end -->
