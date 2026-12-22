# Channex: List Rate Plans

Retrieves rate plans from your Channex account.

```
POST https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-rate-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channex `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-rate-plans/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-rate-plans/run', {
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
      "data": [
        {
          "attributes": {
            "currency": "string",
            "rate_mode": "string",
            "sell_mode": "string",
            "title": "string"
          },
          "id": "string",
          "relationships": {
            "property": {
              "data": {
                "id": "string"
              }
            },
            "room_type": {
              "data": {
                "id": "string"
              }
            }
          },
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].attributes.currency` | string |  |
| `data[].attributes.rate_mode` | string |  |
| `data[].attributes.sell_mode` | string |  |
| `data[].attributes.title` | string |  |
| `data[].id` | string |  |
| `data[].relationships.property.data.id` | string |  |
| `data[].relationships.room_type.data.id` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native Channex API, this operation is `GET /rate_plans` (base URL `https://staging.channex.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rate-plans.md) for the provider-specific parameters and requirements.

