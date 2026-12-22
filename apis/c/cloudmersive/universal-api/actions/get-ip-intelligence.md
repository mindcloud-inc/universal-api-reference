# Cloudmersive: Get IP Intelligence

Retrieves IP intelligence from Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-ip-intelligence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-ip-intelligence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-ip-intelligence/run', {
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
| `value` | string | no | IP address to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currencyCode": "string",
      "currencyName": "Ava Chen",
      "isBot": true,
      "isEu": true,
      "isThreat": true,
      "isTorNode": true,
      "location": {
        "countryCode": "string",
        "countryName": "Ava Chen",
        "latitude": 1,
        "longitude": 1,
        "timezoneStandardName": "Ava Chen"
      },
      "regionArea": "string",
      "subregionArea": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currencyCode` | string |  |
| `currencyName` | string |  |
| `isBot` | boolean |  |
| `isEu` | boolean |  |
| `isThreat` | boolean |  |
| `isTorNode` | boolean |  |
| `location.countryCode` | string |  |
| `location.countryName` | string |  |
| `location.latitude` | number |  |
| `location.longitude` | number |  |
| `location.timezoneStandardName` | string |  |
| `regionArea` | string |  |
| `subregionArea` | string |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/ip/intelligence` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-intelligence.md) for the provider-specific parameters and requirements.

