### Install
To Manually install homebridge-honeywell-home run this command:

```
npm install -g --unsafe-perm homebridge-honeywell-home
```
### Configuration
There are four values you need to put into the credentials object below.

The [honeywellhome-api](https://github.com/donavanbecker/honeywellhome-api) explains how to generate these. If you're already running homebridge on your system, then you already have a ~/.homebridge/config.json file.

```
"platforms": [
    {
        "platform": "HoneywellHome",
        "name": "HoneywellHome",
        "credentials": {
            "consumerKey": "...",
            "consumerSecret": "...",
            "accessToken": "...",
            "refreshToken": "..."
        }
    }
]
```

Otherwise,
you are going to add a new entry to the `platforms` array.

This is a "dynamic" platform plugin,
so it will automatically look for all devices accessible to your Honeywell Home account.