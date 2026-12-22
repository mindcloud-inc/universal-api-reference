# Readwise: Bulk Update Reader Documents

Updates multiple documents in Readwise Reader.

```
POST https://connect.mindcloud.co/v2/universal/apps/readwise/actions/bulk-update-reader-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Readwise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/readwise/actions/bulk-update-reader-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "updates": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/readwise/actions/bulk-update-reader-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "updates": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `updates` | list<object> | yes | List of update objects. Each item must include id and may include title, author, summary, published_date, image_url, seen, location, category, tags, or notes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "id": "string",
      "results": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `id` | string |  |
| `results[]` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native Readwise API, this operation is `PATCH /api/v3/bulk_update/` (base URL `https://readwise.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-update-reader-documents.md) for the provider-specific parameters and requirements.

