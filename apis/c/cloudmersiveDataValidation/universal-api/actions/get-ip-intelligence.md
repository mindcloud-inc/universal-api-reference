# Cloudmersive Data Validation: Get IP Intelligence

Retrieves IP intelligence from Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/get-ip-intelligence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/get-ip-intelligence/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/get-ip-intelligence/run', {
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
| `value` | string | yes | IP address to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CurrencyCode": "string",
      "CurrencyName": "Ava Chen",
      "IsBot": true,
      "IsEU": true,
      "IsThreat": true,
      "IsTorNode": true,
      "Location": {
        "City": "string",
        "CountryCode": "string",
        "CountryName": "Ava Chen",
        "Latitude": 1,
        "Longitude": 1,
        "RegionCode": "string",
        "RegionName": "Ava Chen",
        "TimezoneStandardName": "Ava Chen",
        "ZipCode": "string"
      },
      "RegionArea": "string",
      "SubregionArea": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CurrencyCode` | string |  |
| `CurrencyName` | string |  |
| `IsBot` | boolean |  |
| `IsEU` | boolean |  |
| `IsThreat` | boolean |  |
| `IsTorNode` | boolean |  |
| `Location.City` | string |  |
| `Location.CountryCode` | string |  |
| `Location.CountryName` | string |  |
| `Location.Latitude` | number |  |
| `Location.Longitude` | number |  |
| `Location.RegionCode` | string |  |
| `Location.RegionName` | string |  |
| `Location.TimezoneStandardName` | string |  |
| `Location.ZipCode` | string |  |
| `RegionArea` | string |  |
| `SubregionArea` | string |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/ip/intelligence` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-intelligence.md) for the provider-specific parameters and requirements.

