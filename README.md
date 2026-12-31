[![version](https://img.shields.io/github/v/release/ankohanse/hass-elite-cloud?style=for-the-badge)](https://github.com/ankohanse/hass-elite-cloud)
[![maintained](https://img.shields.io/maintenance/yes/2027?style=for-the-badge)](https://github.com/ankohanse/hass-elite-cloud)
[![license](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](https://github.com/ankohanse/hass-elite-cloud/blob/main/LICENSE)
[![buy_me_a_coffee](https://img.shields.io/badge/If%20you%20like%20it-Buy%20me%20a%20coffee-yellow.svg?style=for-the-badge)](https://www.buymeacoffee.com/ankohanse)


# Elite Cloud

[Home Assistant](https://home-assistant.io/) Custom Integration for Arrowhead Alarm Systems ESL, ESL-2, Elite S and Elite S devices.
It is likely that other systems supported by the Elite Cloud app will function with this integration as well.

This component connects to the the Elite Cloud servers and automatically determines which devices are available there for the specified account.

There are several other Home Assistant integrations available for Arrowhead alarm systems, so make sure you choose the right one:
- [Elite Cloud](https://github.com/ankohanse/hass-elite-cloud): - This integration - For Elite Control (ESL, ESL-2, Elite S and Elite S) devices connected to Elite Cloud (via the Arrowhead IOT module).
- [Crow Runner](https://community.home-assistant.io/t/custom-component-crow-runner-arrowhead-aap-8-16-alarm-ip-module): For ESL devices via the older Arrowhead IP module using local connection.
- [AAP Alarm](https://github.com/osotechie/ha_aapalarm): For ESL devices via the RS232-BD or the older Arrowhead IP module (needs specific firmware version) using local connection.
- [Arrohead Alarm](https://github.com/thanoskas/arrowhead_alarm): version 2.x for ECi series, or version 1.x for Elite SX, both using local connection

# Prerequisites
This library depends on the backend servers for the Elite Cloud app to retrieve the device information from. 

Before using this library, the Elite Cloud app must have been used to link the alarm device to the Arrowhead Elite Cloud services.

<!-- ha-marketplace:exclude-start -->
# Installation

This custom integration is available via Home Assistant Marketplace.
1. Go to Settings → Marketplace and search for 'elitecloud'.
2. Click on the found item to display this readme (this page).
3. At the top of the page press 'Install'
5. Follow the displayed setup steps

<!-- ha-marketplace:exclude-end -->

# Configuration

## Step 1 - Connection details
The following properties are required to connect to the Elite Cloud servers:
- Username: email address as registered with Elite Cloud
- Password: password associated with the username
  
![setup_step_1](documentation/setup_step_user.png)

## Step 2 - Finish
The integration will try to connect to the Elite Cloud servers to retrieven the user's devices.
If this succeeds, it will create entities for the found area's, sensors and controls.

![setup_step_2](documentation/setup_step_finish.png)

## Devices
After succcessful setup, all devices from the Elite Cloud account should show up in a list.

![controller_list](documentation/controller_list.png)

On the individual device pages, the hardware related device information is displayed, together with sensors typically grouped into main entity controls, sensors and configuration.

Any entities that you do not need can be manually disabled using the Home Assistant integration pages.

![controller_detail](documentation/controller_detail.png)

# Troubleshooting
Please set your logging for the this custom component to debug during initial setup phase. If everything works well, you are safe to remove the debug logging:

```yaml
logger:
  default: warn
  logs:
    custom_components.elitecloud: debug
```