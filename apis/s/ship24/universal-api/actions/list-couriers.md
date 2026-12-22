# Ship24: List Couriers

Retrieves all available couriers from Ship24.

```
POST https://connect.mindcloud.co/v2/universal/apps/ship24/actions/list-couriers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ship24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ship24/actions/list-couriers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ship24/actions/list-couriers/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "countryCode": {},
      "courierCode": "string",
      "courierName": "Ava Chen",
      "isDeprecated": true,
      "isPost": true,
      "requiredFields": {},
      "website": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | object |  |
| `courierCode` | string |  |
| `courierName` | string |  |
| `isDeprecated` | boolean |  |
| `isPost` | boolean |  |
| `requiredFields` | object |  |
| `website` | object |  |

## Native endpoint

Through the native Ship24 API, this operation is `GET /public/v1/couriers` (base URL `https://api.ship24.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-couriers.md) for the provider-specific parameters and requirements.

