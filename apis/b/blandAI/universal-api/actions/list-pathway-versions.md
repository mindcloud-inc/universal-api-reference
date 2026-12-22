# Bland AI: List Pathway Versions

Retrieves pathway versions from Bland AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/list-pathway-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bland AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/list-pathway-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/list-pathway-versions/run', {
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
      "id": "string",
      "is_latest": true,
      "name": "Ava Chen",
      "version_number": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `id` | string |  |
| `is_latest` | boolean |  |
| `name` | string |  |
| `version_number` | number |  |

## Native endpoint

Through the native Bland AI API, this operation is `GET /v1/pathway/{pathway_id}/versions` (base URL `https://api.bland.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pathway-versions.md) for the provider-specific parameters and requirements.

