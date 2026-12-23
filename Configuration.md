⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Resideo",
   "credentials": {
      "consumerKey": "your-consumer-key",
      "consumerSecret": "your-consumer-secret",
      "refreshToken": "your-refresh-token"
   },
   "platform": "Resideo"
}
```

- ⚠️ The `"platform": "Resideo"` line **must not** be changed
- The credentials come from the Resideo developer portal - the plugin settings screen in the Homebridge UI can walk you through linking your account, which is much easier than creating them manually.

## Linking your Resideo account

The credentials above come from a (free) Resideo developer account. To create them:

1. Login to or create an account at the [Resideo developer portal](https://developer.honeywellhome.com/user)
   - This developer account is separate from the Resideo/First Alert account you use in the app
2. Click **Create New App**
3. Give your application a name
4. Copy the hostname shown on point 3 of the intro page into the **Callback URL** field

<img src="https://user-images.githubusercontent.com/9875439/133935459-091af658-b51c-4d69-987c-028b67b45e84.png" width="400px">

5. Enter the generated consumer key and secret into the plugin settings screen of the Homebridge UI

<img src="https://user-images.githubusercontent.com/9875439/133935243-1a0db200-e47a-46d4-9060-114e2704876f.png" width="400px">

6. Click **Link Account**
7. Login to your Resideo account at [account.resideo.com](https://account.resideo.com)
8. Click **Allow**
9. Select devices - selecting all is recommended, as unwanted devices can be hidden later by device ID
10. Click **Connect**, then **Save**
    - If you plan to run the plugin in a child bridge, configure that now before restarting - remember the child bridge must be added to the Home app for the accessories to appear
11. Restart Homebridge

## Credentials (`credentials`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `consumerKey` | `string` | - | Consumer Key |
| `consumerSecret` | `string` | - | Consumer Secret |
| `refreshToken` | `string` | - | Refresh Token |
| `notice` | `string` | `Keep your tokens a secret!` | Notice |

## Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `preferMatter` | `boolean` | `true` | When Matter is available in Homebridge v2.0+, prefer registering devices as Matter accessories. Requires enableMatter to also be true. |
| `enableMatter` | `boolean` | `true` | Allow the plugin to use the Homebridge Matter API (Homebridge v2.0+). Set to false to always use the HAP path. |
| `devices` | `array` | - |  |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the Resideo service. |
| `pushRate` | `number` | - | Indicates the number of seconds between pushes to Honewell Home API. |
| `logging` | `string` | `default` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard, and also shows debug messages when Homebridge's own debug mode is on. |
| `allowInvalidCharacters` | `boolean` | - | If true, invalid characters will be allowed in the device name. |
| `convertUnits` | `string` | `auto` | Override automatic API unit handling when temperatures are reported with the wrong unit. |
