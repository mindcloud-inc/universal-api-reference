# Anchor: List Profiles

Retrieves profiles from Anchor.

```
POST https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anchor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-profiles/run', {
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
      "count": 1,
      "items": [
        {
          "created_at": "string",
          "description": "string",
          "name": "Ava Chen",
          "session_id": "string",
          "source": "string",
          "status": "string"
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
| `count` | number |  |
| `items[].created_at` | string |  |
| `items[].description` | string |  |
| `items[].name` | string |  |
| `items[].session_id` | string |  |
| `items[].source` | string |  |
| `items[].status` | string |  |

## Native endpoint

Through the native Anchor API, this operation is `GET /v1/profiles` (base URL `https://api.anchorbrowser.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-profiles.md) for the provider-specific parameters and requirements.

