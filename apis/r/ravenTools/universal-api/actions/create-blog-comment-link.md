# Raven Tools: Create Blog Comment Link

Creates a new blog comment link in Raven Tools.

```
POST https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/create-blog-comment-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raven Tools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/create-blog-comment-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "JSON array with one blog comment Raven link record to create."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/create-blog-comment-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link": "JSON array with one blog comment Raven link record to create."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `link` | string | yes | JSON-encoded string for one blog-comment Raven link record. Default: `[{"domain":"codex-raven-tools-verify-20260408.example","status":"active","link url":"https://mindcloud.co/comment","link text":"Comment Raven Link","link type":"Blog Comment","website url":"https://example.com/comment","website type":"Other"}]`. Example: `JSON array with one blog comment Raven link record to create.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | number | Created Raven link id. |

## Native endpoint

Through the native Raven Tools API, this operation is `GET /api` (base URL `https://api.raventools.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-blog-comment-link.md) for the provider-specific parameters and requirements.

