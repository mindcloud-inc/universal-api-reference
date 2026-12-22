# Robopost: Get Unread Count

Retrieves the unread inbox count from Robopost.

```
POST https://connect.mindcloud.co/v2/universal/apps/robopost/actions/get-unread-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Robopost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/robopost/actions/get-unread-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/robopost/actions/get-unread-count/run', {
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
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Total unread social inbox item count. |

## Native endpoint

Through the native Robopost API, this operation is `GET /social_inbox_items/unread/count` (base URL `https://public-api.robopost.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-unread-count.md) for the provider-specific parameters and requirements.

