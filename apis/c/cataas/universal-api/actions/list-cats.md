# Cataas: List Cats



```
POST https://connect.mindcloud.co/v2/universal/apps/cataas/actions/list-cats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cataas `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cataas/actions/list-cats/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cataas/actions/list-cats/run', {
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
| `tags` | string | no | Return only cats matching this tag expression. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "id": "string",
      "mimetype": "string",
      "tags": [
        "string"
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | Timestamp returned by the current Cataas runtime. |
| `id` | string | Cat identifier. |
| `mimetype` | string | Media MIME type. |
| `tags` | array<string> | Tags associated with the cat. |
| `url` | string | Direct Cataas URL returned by the current runtime. |

## Native endpoint

Through the native Cataas API, this operation is `GET /api/cats` (base URL `https://cataas.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-cats.md) for the provider-specific parameters and requirements.

