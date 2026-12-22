# Paycom: List Locations



```
POST https://connect.mindcloud.co/v2/universal/apps/paycom/actions/list-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paycom `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paycom/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paycom/actions/list-locations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "city": "string",
      "country": "string",
      "description": "string",
      "eEOCUnitNumber": "string",
      "facilityId": "string",
      "hiringSite": true,
      "locationHidden": true,
      "locationid": 1,
      "state": "string",
      "vETS4212HiringLocation": true,
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `city` | string |  |
| `country` | string |  |
| `description` | string |  |
| `eEOCUnitNumber` | string |  |
| `facilityId` | string |  |
| `hiringSite` | boolean |  |
| `locationHidden` | boolean |  |
| `locationid` | number |  |
| `state` | string |  |
| `vETS4212HiringLocation` | boolean |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Paycom API, this operation is `GET api/v1/cl/locations` (base URL `https://api.paycomonline.net/v4/rest/index.php/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-locations.md) for the provider-specific parameters and requirements.

