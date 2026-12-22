# Podscan: Search Publishers

Finds publishers in Podscan by search text.

```
POST https://connect.mindcloud.co/v2/universal/apps/podscan/actions/search-publishers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/search-publishers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podscan/actions/search-publishers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | The publisher search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filters": {},
      "pagination": {},
      "publishers": [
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
| `filters` | object |  |
| `pagination` | object |  |
| `publishers` | array<object> |  |

## Native endpoint

Through the native Podscan API, this operation is `GET /publishers/search` (base URL `https://podscan.fm/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-publishers.md) for the provider-specific parameters and requirements.

