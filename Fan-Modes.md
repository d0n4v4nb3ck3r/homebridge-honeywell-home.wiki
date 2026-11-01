HoneyWell Fan Options | [Active](https://developers.homebridge.io/#/characteristic/Active) Active/Inactive | [TargetFanState](https://developers.homebridge.io/#/characteristic/TargetFanState) Auto/Manual | Honeywell Mode
-----|-----|------|-------
On/Auto/Circulate|Active|Manual| Set fan to On
On/Auto/Circulate|Inactive|Manual| Set fan to circulate
On/Auto/Circulate|Active|Auto| Set fan to On
On/Auto/Circulate|Inactive|Auto| Set fan to Auto

These are the default modes. You can change which Honeywell mode each row sends with **Fan Mode Mapping** in the thermostat's device settings:

- **Auto Mode** is used for Inactive + Auto.
- **Manual/Active Mode** is used for Active + Manual, and for Active + Auto.
- **Manual/Inactive Mode** is used for Inactive + Manual.
