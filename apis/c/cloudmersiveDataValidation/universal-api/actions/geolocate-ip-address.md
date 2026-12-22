# Cloudmersive Data Validation: Geolocate IP Address

Geolocates an IP address with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/geolocate-ip-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/geolocate-ip-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/geolocate-ip-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | string | yes | IP address to geolocate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "City": "string",
      "CountryCode": "string",
      "CountryName": "Ava Chen",
      "Latitude": 1,
      "Longitude": 1,
      "RegionCode": "string",
      "RegionName": "Ava Chen",
      "TimezoneStandardName": "Ava Chen",
      "ZipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `City` | string |  |
| `CountryCode` | string |  |
| `CountryName` | string |  |
| `Latitude` | number |  |
| `Longitude` | number |  |
| `RegionCode` | string |  |
| `RegionName` | string |  |
| `TimezoneStandardName` | string |  |
| `ZipCode` | string |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/ip/geolocate` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/geolocate-ip-address.md) for the provider-specific parameters and requirements.

