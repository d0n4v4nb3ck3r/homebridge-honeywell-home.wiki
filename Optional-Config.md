The `options` line may be omitted.

If present, `options.ttl` indicates the number of seconds between polls of the Honeywell Home service.
The default is `"ttl: 60"`.

```json
"platforms": [
    {
        "platform": "HoneywellHome",
        "name": "HoneywellHome",
        "credentials": {
            "consumerKey": "...",
            "consumerSecret": "...",
            "accessToken": "...",
            "refreshToken": "..."
        },
        "options": {
            "ttl": 600,
            "verboseP": false
        }
    }
]
```