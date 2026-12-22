# IP2Location.io IP Geolocation: Get IP Geolocation

Retrieves IP geolocation details from IP2Location.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/get-ip-geolocation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IP2Location.io IP Geolocation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "8.8.8.8"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/get-ip-geolocation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "8.8.8.8"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | IPv4 or IPv6 address to look up. Example: `8.8.8.8`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lang` | string | no | ISO 639-1 language code for translated continent, country, region, and city names. Available on Plus and Security plans only. Example: `fr`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "as": "string",
      "asn": "string",
      "cityName": "Ava Chen",
      "countryCode": "string",
      "countryName": "Ava Chen",
      "ip": "string",
      "isProxy": true,
      "latitude": 1,
      "longitude": 1,
      "regionName": "Ava Chen",
      "timeZone": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `as` | string |  |
| `asn` | string |  |
| `cityName` | string |  |
| `countryCode` | string |  |
| `countryName` | string |  |
| `ip` | string |  |
| `isProxy` | boolean |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `regionName` | string |  |
| `timeZone` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native IP2Location.io IP Geolocation API, this operation is `GET /` (base URL `https://api.ip2location.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-geolocation.md) for the provider-specific parameters and requirements.

