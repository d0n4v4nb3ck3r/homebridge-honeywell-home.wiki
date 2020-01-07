There are four values you need to put into the credentials object below.

The honeywell-api repository explains how to generate these. If you're already running homebridge on your system, then you already have a ~/.homebridge/config.json file.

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