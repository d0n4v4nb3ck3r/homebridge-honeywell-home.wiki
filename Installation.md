## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `homebridge-honeywell-home` and click 'Install'.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm install -g --unsafe-perm homebridge-honeywell-home
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your HoneywellHome CustomerKey and CustomerSecret you got from the [Honeywell Home Developer Website](https://developer.honeywellhome.com).

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.


## 3. Restart

And voila your supported Honeywell Home devices *should* be added to your Homebridge instance.