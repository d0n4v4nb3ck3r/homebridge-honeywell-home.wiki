Honeywell requires developers to have an developer account to be able access to their api. We will set that up first.

* `npx -p honeywell-api`

After entering your information, you will see a `access_token` & `refresh_token` in the output.  Copy the tokens and open up your config file for homebridge/hoobs. Add `"access_token": "TOKEN FROM COMMAND ABOVE"` & `"refresh_token": "TOKEN FROM COMMAND ABOVE"`.  Restart your home automation app (homebridge, hoops, etc.) and Honeywell will authenticate successfully.

**Note:** Your `access_token` & `refresh_token` are used to access the Honeywell API, if you get error that looks like this: 

`[Homebridge] [12/31/2019, 1:54:22 PM] [HoneywellHome] _roundTrip error: HTTP response 401 Unauthorized`

`[Homebridge] [12/31/2019, 1:54:22 PM] [HoneywellHome] roundTrip locations: Error: HTTP response 401 Unauthorized`

`[Homebridge] [12/31/2019, 1:54:22 PM] [HoneywellHome] details { code: '401', message: 'Invalid or expired accesstoken' }`

`[Homebridge] [12/31/2019, 1:54:22 PM] [HoneywellHome] poll failed:Error: HTTP response 401 Unauthorized~.`

You will have to get a new `access_token` & `refresh_token`.