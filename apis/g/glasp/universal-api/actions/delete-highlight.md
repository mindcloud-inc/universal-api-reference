# Glasp: Delete Highlight

Deletes a Glasp highlight or all highlights in a document.

```
POST https://connect.mindcloud.co/v2/universal/apps/glasp/actions/delete-highlight/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Glasp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/glasp/actions/delete-highlight/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "highlightId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/glasp/actions/delete-highlight/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "highlightId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Document URL that owns the highlight. |
| `highlightId` | string | yes | Identifier of the Glasp highlight to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "highlightId": "string",
        "url": "https://example.com"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Deletion payload returned by Glasp. |
| `data.highlightId` | string | Highlight identifier that Glasp deleted. |
| `data.url` | string | Source URL that owned the deleted highlight. |
| `message` | string | Deletion status message from Glasp. |

## Native endpoint

Through the native Glasp API, this operation is `DELETE /v1/highlights/delete` (base URL `https://api.glasp.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-highlight.md) for the provider-specific parameters and requirements.

