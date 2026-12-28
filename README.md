# Hardware Health Monitor for Splunk

**Download:** [hardware_health_monitor_for_splunk-1.0.0.tgz](https://github.com/zmour/hardware_health_monitor_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Temperatures, fans, voltages, power and graphics cards of your Linux servers: what is close to its limit, what stopped, which cards nobody uses. Free for any use. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Hardware Health Add-on for Splunk, on the forwarders
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- Linux servers only, and no sensor in a virtual machine
- NVIDIA is a trademark of NVIDIA Corporation, which has no link with this app

## Third-party content

three.js (MIT), see LICENSES/three.txt

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- hh_index: index IN (main, os, hardware)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Cards](.github/screenshots/2_cards.png)

![Sources](.github/screenshots/3_sources.png)

![Guide](.github/screenshots/4_guide.png)
