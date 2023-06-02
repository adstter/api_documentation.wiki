## `PUT` /_ah/api/api/v3/devices/{deviceId}

This endpoint updates the device information with specified version details.

### URL

`https://papirodev.appspot.com/_ah/api/api/v3/devices/{deviceId}`

### Method

`PUT`

### URL Parameters

`deviceId`: string (required) - The unique identifier for the device to be updated. 

### Data Parameters

The expected format of the request payload is a JSON object:

```json
{
  "platform": string,
  "version": long,
  "systemVersion": string
}
```

* platform: (required) Specifies the platform of the device. Accepted values: WEBOS, ELECTRON, WINDOWS, LINUX, MAC, ANDROID, IOS, TIZEN, WEB.
* version: (required) Specifies the version of the device as a long value.
* systemVersion: (required) Specifies the system version of the device as a string.

### Example

```bash
curl -X PUT 'https://papirodev.appspot.com/_ah/api/api/v3/devices/{deviceId}' \
-H 'Content-Type: application/json' \
-d '{
  "platform": "ANDROID",
  "version": 2023051000,
  "systemVersion": "Android 3x"
}'
```

### Response

* 200 OK: The device information was successfully updated.
* 400 Bad Request: The request was unacceptable, often due to missing a required parameter or invalid input.
* 404 Not Found: The specified deviceId could not be found.
* 500 Internal Server Error: The server encountered an error while processing the request.

### Notes

Make sure to replace `{deviceId}` with the actual device ID in the URL.
All fields in the request body are required. If any of them is missing or invalid, a `400 Bad Request` error will be returned.
The API does not validate if the systemVersion matches the platform. This has to be ensured by the caller.

### Version in platform
This will enable to see the device version in the `devices` pages in the platform.

![image](https://github.com/adstter/api_documentation/assets/4163099/052405fb-ef46-4a9e-962d-9d16def00b3f)
