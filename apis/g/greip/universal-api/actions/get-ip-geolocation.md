# Greip - Fraud Prevention: Get IP Geolocation

Retrieves IP geolocation data from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-ip-geolocation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-ip-geolocation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params` | string | no | Comma-separated response modules to include, such as security, currency, timezone, location, or device. |
| `lang` | string | no | Response language. Greip documents EN, AR, DE, FR, ES, JA, ZH, and RU. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asn": {},
      "bogon": true,
      "cityName": "Ava Chen",
      "continentCode": "string",
      "continentGeoNameID": 1,
      "continentName": "Ava Chen",
      "countryCode": "string",
      "countryGeoNameID": 1,
      "countryName": "Ava Chen",
      "ip": "string",
      "iPNumber": 1,
      "ipType": "string",
      "latitude": "string",
      "longitude": "string",
      "regionName": "Ava Chen",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asn` | object |  |
| `bogon` | boolean |  |
| `cityName` | string |  |
| `continentCode` | string |  |
| `continentGeoNameID` | number |  |
| `continentName` | string |  |
| `countryCode` | string |  |
| `countryGeoNameID` | number |  |
| `countryName` | string |  |
| `ip` | string |  |
| `iPNumber` | number |  |
| `ipType` | string |  |
| `latitude` | string |  |
| `longitude` | string |  |
| `regionName` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /geoip` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-geolocation.md) for the provider-specific parameters and requirements.

