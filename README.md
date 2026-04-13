# Hildebrand Glow (Bright App) Integration for Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/v/release/zMastaa/hildebrand-glow-ha)](https://github.com/zMastaa/hildebrand-glow-ha/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Home Assistant custom integration for UK SMETS2 smart meters using the Hildebrand Glow / Bright app API.

## Features

- **Easy Setup**: Configure through the Home Assistant UI with just your Bright app credentials — no YAML required
- **Multiple Meter Support**: Each smart meter on your account is created as a separate device with its own sensors
- **Automatic Tariff Fetching**: Electricity and gas rates are fetched directly from your Glowmarkt account — no manual entry needed
- **Up to 6 Sensors per Meter**: Consumption, API-reported costs, calculated daily costs, and standing charges
- **Energy Dashboard Compatible**: Works with Home Assistant's Energy Dashboard
- **Auto Updates**: Data refreshes every 5 minutes

## Sensors Created

The following sensors are created for each smart meter found on your account. Sensor names are taken from the Glowmarkt API.

| Sensor | Description |
|--------|-------------|
| Electricity Consumption | Daily electricity usage (kWh) |
| Gas Consumption | Daily gas usage (kWh) |
| Electricity Cost (API) | Cost reported directly by the Glowmarkt API |
| Gas Cost (API) | Cost reported directly by the Glowmarkt API |
| Electricity Daily Cost | Calculated using your account tariff: (usage × rate) + standing charge |
| Gas Daily Cost | Calculated using your account tariff: (usage × rate) + standing charge |
| Total Daily Energy Cost | Combined electricity + gas calculated costs |
| Daily Standing Charges | Combined electricity + gas standing charges from your account tariff |
| Electricity Unit Rate | Current electricity rate (p/kWh) fetched from your account tariff |
| Electricity Standing Charge | Current electricity standing charge (p/day) fetched from your account tariff |
| Gas Unit Rate | Current gas rate (p/kWh) fetched from your account tariff |
| Gas Standing Charge | Current gas standing charge (p/day) fetched from your account tariff |

> The API cost sensors are only created if your meter reports cost data via the Glowmarkt API. Not all accounts provide this.

> Tariff rate sensors update every 5 minutes alongside all other data, so dynamic tariffs (such as Agile Octopus) are reflected within 5 minutes of a rate change.

## Prerequisites

1. A UK SMETS2 smart meter
2. A [Hildebrand Bright app](https://www.hildebrand.co.uk/bright/) account linked to your smart meter
3. Home Assistant 2024.1.0 or newer

## Installation

### HACS (Recommended)

1. Open HACS in Home Assistant
2. Click the three dots menu → **Custom repositories**
3. Add `https://github.com/zMastaa/hildebrand-glow-ha` as an **Integration**
4. Search for "Hildebrand Glow" and click **Download**
5. Restart Home Assistant

### Manual Installation

1. Download the latest release from [GitHub](https://github.com/zMastaa/hildebrand-glow-ha/releases)
2. Extract and copy the `custom_components/hildebrand_glow` folder to your Home Assistant `config/custom_components/` directory
3. Restart Home Assistant

## Configuration

1. Go to **Settings → Devices & Services**
2. Click **+ Add Integration**
3. Search for **"Hildebrand Glow"**
4. Enter your Bright app credentials (email and password)

A separate device will be created for each smart meter on your account. Tariff rates are fetched automatically from the Glowmarkt API and used to calculate daily costs.

## Energy Dashboard Setup

To use with the Energy Dashboard:

1. Go to **Settings → Dashboards → Energy**
2. Add **Electricity grid consumption** for each meter device
3. Add **Gas consumption** for each meter device

> Sensor entity IDs will vary depending on the meter name returned by your Glowmarkt account.

## Data Availability

**Important**: Smart meter data from the Glowmarkt API typically has a 24-48 hour delay. Sensors show the most recent available data and will display as unavailable on a fresh install until data comes through.

For near real-time data, consider using a Glow CAD/IHD device with local MQTT.

## Troubleshooting

### No resources found
- Ensure your Bright app account is properly linked to your smart meter
- Check that you can see data in the Bright mobile app

### Invalid credentials
- Verify your email and password work in the Bright mobile app
- Passwords are case-sensitive

### Sensors showing unavailable after setup
- This is expected for the first 24-48 hours on a fresh install due to the API data delay
- Enable debug logging to inspect what the API is returning:
  ```yaml
  logger:
    default: warning
    logs:
      custom_components.hildebrand_glow: debug
  ```

### Calculated cost sensors showing unavailable
- Tariff data is fetched from the Glowmarkt API — if your account does not have tariff information set up, these sensors will remain unavailable

### Sensors showing unavailable after working previously
- Check your internet connection
- The Glowmarkt API may be temporarily unavailable
- Check Home Assistant logs for specific error messages

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Hildebrand Technology](https://www.hildebrand.co.uk/) for the Glowmarkt API
- The Home Assistant community

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
