# Jetbuilt: Get Company



```
POST https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jetbuilt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-company/run', {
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
      "createdAt": "string",
      "id": 1,
      "locations": [
        {
          "address": "string",
          "city": "string",
          "country": "string",
          "createdAt": "string",
          "id": 1,
          "name": "Ava Chen",
          "productDatabaseId": 1,
          "state": "string",
          "timeZone": "string",
          "updatedAt": "string",
          "zipcode": "string"
        }
      ],
      "name": "Ava Chen",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `id` | number |  |
| `locations` | array<object> |  |
| `locations[].address` | string |  |
| `locations[].city` | string |  |
| `locations[].country` | string |  |
| `locations[].createdAt` | string |  |
| `locations[].id` | number |  |
| `locations[].name` | string |  |
| `locations[].productDatabaseId` | number |  |
| `locations[].state` | string |  |
| `locations[].timeZone` | string |  |
| `locations[].updatedAt` | string |  |
| `locations[].zipcode` | string |  |
| `name` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Jetbuilt API, this operation is `GET company` (base URL `https://app.jetbuilt.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company.md) for the provider-specific parameters and requirements.

