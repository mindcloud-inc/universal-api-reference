# SEOTakeoff: List Keywords



```
POST https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/list-keywords/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SEOTakeoff `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/list-keywords/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/list-keywords/run', {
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
      "cluster_id": "string",
      "cluster_name": "Ava Chen",
      "created_at": "2026-05-07T12:00:00.000Z",
      "difficulty": 1,
      "id": "string",
      "keyword": "string",
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cluster_id` | string |  |
| `cluster_name` | string |  |
| `created_at` | date |  |
| `difficulty` | number |  |
| `id` | string |  |
| `keyword` | string |  |
| `volume` | number |  |

## Native endpoint

Through the native SEOTakeoff API, this operation is `GET /api/zapier/keywords` (base URL `https://api.seotakeoff.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-keywords.md) for the provider-specific parameters and requirements.

