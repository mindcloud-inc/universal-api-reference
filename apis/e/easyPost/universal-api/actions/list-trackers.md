# EasyPost: List Trackers

Retrieves a list of trackers from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-trackers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-trackers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-trackers/run', {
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
      "carrier": "string",
      "id": "string",
      "mode": "string",
      "object": "string",
      "publicUrl": "https://example.com",
      "status": "string",
      "statusDetail": "string",
      "trackingCode": "string",
      "trackingDetails": [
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
| `carrier` | string |  |
| `id` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `publicUrl` | string |  |
| `status` | string |  |
| `statusDetail` | string |  |
| `trackingCode` | string |  |
| `trackingDetails` | array<object> |  |

## Native endpoint

Through the native EasyPost API, this operation is `GET /trackers` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-trackers.md) for the provider-specific parameters and requirements.

