# Short.io: Add Single Tag to Links in Bulk

Adds a tag to links in bulk in Short.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortio/actions/add-single-tag-to-links-in-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Short.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortio/actions/add-single-tag-to-links-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tag": "string",
    "linkIds[]": [
      "https://example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortio/actions/add-single-tag-to-links-in-bulk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tag": "string",
      "linkIds[]": ["https://example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tag` | string | yes | Tag to append. |
| `linkIds[]` | array<string> | yes | Array of link IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |

## Native endpoint

Through the native Short.io API, this operation is `POST /tags/bulk` (base URL `https://api.short.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-single-tag-to-links-in-bulk.md) for the provider-specific parameters and requirements.

