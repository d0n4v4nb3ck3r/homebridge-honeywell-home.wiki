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

1. Login or create an account at the [Resideo developer portal](https://developer.honeywellhome.com/user).
2. Click **Create New App**, give your application a name, and copy the hostname shown in the plugin settings intro into the **Callback URL** field.

<p align="center">

<img alt="Resideo developer portal app setup" src="https://user-images.githubusercontent.com/9875439/192078620-6998511c-1c11-4e06-b7e1-475b22ef5180.png" width="300px">

</p>

3. Enter the generated consumer key and secret into the plugin settings and click **Link Account**.

<p align="center">

<img alt="Resideo account linking" src="https://user-images.githubusercontent.com/9875439/192078614-e568d121-e0e4-4123-bdda-4238e8a6e601.png" width="300px">

</p>

4. Login to your Resideo account, click **Allow**, select your devices, and click **Connect**.
   - Selecting all devices is recommended - you can hide devices you don't want in the Home app later, by device ID.
5. Click **Save** and restart Homebridge.
   - If you plan to run this plugin in a child bridge, configure that before restarting, and remember to add the child bridge to the Home app.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Resideo devices *should* be added to your Homebridge instance.
