Here are some of the common problems you may experience with the plugin and how to resolve them.

### "Missing Access Token. Re-Link Your Resideo Account."

The plugin could not get an access token from Resideo, so it cannot find your devices. You may also see `Please re-link your account in the Homebridge UI.`

* Open the plugin settings in the Homebridge UI and go to the **Account** tab.
* Enter your Consumer Key and Consumer Secret, click **Relink Account** (or **Link Account**), and sign in with your Honeywell Home / Resideo app account.
* Restart Homebridge.

### "Too Many Requests"

Resideo limits how often its API can be called. If you see `Too Many Requests` in the log, the plugin is asking for updates too often.

* Increase the **Refresh Rate** in the plugin settings. This is the number of seconds between updates, so a bigger number means fewer requests. Each device also has its own **Device Refresh Rate**.
* Restart Homebridge.

### Clear Cache

To remove a single Resideo accessory from the Homebridge cache:

* In the Homebridge UI, open **Settings**.
* In the **Accessories** section, click **Remove Individual Accessories**.
* Find the Resideo accessory you want to remove, and remove it.
* Homebridge restarts, and the plugin adds the accessory again as if it was new.
