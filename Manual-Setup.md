### Manual Install

```
npm install -g --unsafe-perm homebridge-honeywell-home
```
### Optional Configuration
There are three values you need to put into the credentials object below.

The [HoneywellHome API](https://github.com/donavanbecker/homebridge-honeywell-home/blob/master/honeywellhome-api/README.md) explains how to generate these. If you're already running homebridge on your system, then you already have a ~/.homebridge/config.json file.
```
"platforms": [
    {
        "platform": "HoneywellHome",
        "name": "HoneywellHome",
        "credentials": {
            "consumerKey": "...",
            "consumerSecret": "...",
            "refreshToken": "..."
        },
        "options": {
            "ttl": 1800,
            "debug": true
        }
    }
]
```
The `options` line may be omitted.

If present, `options.ttl` indicates the number of seconds between polls of the Honeywell Home service.
The default is `"ttl: 1800"`.