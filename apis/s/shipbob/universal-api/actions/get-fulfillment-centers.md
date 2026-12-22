# ShipBob: Get Fulfillment Centers



```
POST https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/get-fulfillment-centers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShipBob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/get-fulfillment-centers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/get-fulfillment-centers/run', {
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
      "address1": "string",
      "address2": "string",
      "city": "Ava Chen",
      "country": "string",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "phoneNumber": "string",
      "state": "string",
      "timezone": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address1` | string |  |
| `address2` | string |  |
| `city` | string |  |
| `country` | string |  |
| `email` | string |  |
| `id` | number |  |
| `name` | string |  |
| `phoneNumber` | string |  |
| `state` | string |  |
| `timezone` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native ShipBob API, this operation is `GET 2026-07/fulfillment-center` (base URL `https://{{credentials.apiSubdomain}}.shipbob.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fulfillment-centers.md) for the provider-specific parameters and requirements.

