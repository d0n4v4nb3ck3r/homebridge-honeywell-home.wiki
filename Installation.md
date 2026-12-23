## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Resideo` and install the `@homebridge-plugins/homebridge-resideo` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-resideo
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin. Its **Account** tab walks you through linking your Resideo account — it runs a small sign-in helper on your Homebridge machine so you never have to handle the login tokens yourself (much easier than creating the developer credentials manually).

> [!IMPORTANT]
> Two different Resideo accounts are involved, and it is easy to mix them up:
>
> - **Developer account** - created at the developer portal. Used only to generate the consumer key and secret in steps 1-3.
> - **Resideo app account** - the email and password you use in the Honeywell Home / Resideo phone app. Used only in the sign-in window in step 4.
>
> Your browser may try to autofill the developer account into the sign-in window. It will not work there.

1. Login or create a **developer** account at the [Resideo developer portal](https://developer.honeywellhome.com/user).
2. Click **Create New App**, give your application a name, and copy the full Callback URL shown in the plugin settings intro into the **Callback URL** field, exactly as shown.

<p align="center">

<img alt="Resideo developer portal app setup" src="https://user-images.githubusercontent.com/9875439/192078620-6998511c-1c11-4e06-b7e1-475b22ef5180.png" width="300px">

</p>

3. Enter the generated consumer key and secret into the plugin settings and click **Link Account**.

<p align="center">

<img alt="Resideo account linking" src="https://user-images.githubusercontent.com/9875439/192078614-e568d121-e0e4-4123-bdda-4238e8a6e601.png" width="300px">

</p>

4. Sign in with your **Resideo app** account, click **Allow**, select your devices, and click **Connect**.
   - Selecting all devices is recommended - you can hide devices you don't want in the Home app later, by device ID.
   - If the sign-in is rejected even though the password is correct, use **Forgot password** in that window and reset it. Resideo has moved this sign-in to a new service and some accounts need a reset before it will accept them.
5. When you see **Config saved**, close the window and restart Homebridge.
   - If you plan to run this plugin in a child bridge, configure that before restarting, and remember to add the child bridge to the Home app.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Resideo devices *should* be added to your Homebridge instance.
