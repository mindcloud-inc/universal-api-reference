# Vooplayer: Global Search

Finds matching records across your Vooplayer account.

```
POST https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/global-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vooplayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/global-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/global-search/run', {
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
      "id": 1,
      "name": "Ava Chen",
      "type": "string",
      "updated": "string",
      "videoGroup": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Matched resource ID. |
| `name` | string | Matched resource name. |
| `type` | string | Matched resource type. |
| `updated` | string | Last updated timestamp. |
| `videoGroup` | string | Owning project ID when applicable. |

## Native endpoint

Through the native Vooplayer API, this operation is `POST /search/global` (base URL `https://api.spotlightr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/global-search.md) for the provider-specific parameters and requirements.

