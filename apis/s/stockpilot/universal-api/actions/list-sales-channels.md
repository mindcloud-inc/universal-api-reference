# Stockpilot: List Sales Channels

Retrieves sales channels from Stockpilot.

```
POST https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/list-sales-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stockpilot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/list-sales-channels/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/list-sales-channels/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number for pagination Default: `1`. |
| `pageSize` | number | no | Number of items per page Default: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels` | array<object> |  |

## Native endpoint

Through the native Stockpilot API, this operation is `GET /sales-channels` (base URL `https://api.stockpilot.dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sales-channels.md) for the provider-specific parameters and requirements.

