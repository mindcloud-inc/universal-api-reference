# Sapling: List Dictionary Entries

Retrieves custom dictionary entries from Sapling.

```
POST https://connect.mindcloud.co/v2/universal/apps/sapling/actions/list-dictionary-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sapling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/list-dictionary-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/list-dictionary-entries/run', {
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
      "created_at": "string",
      "entry": "string",
      "id": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `entry` | string |  |
| `id` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Sapling API, this operation is `GET /api/v1/dictionary` (base URL `https://api.sapling.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dictionary-entries.md) for the provider-specific parameters and requirements.

