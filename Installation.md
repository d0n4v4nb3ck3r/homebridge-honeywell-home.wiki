## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Resideo` and install the `@homebridge-plugins/homebridge-resideo` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-resideo
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin which can walk you through linking your Resideo account (much easier than creating the developer credentials manually).

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Resideo devices *should* be added to your Homebridge instance.
