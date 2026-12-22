# Ayrshare: Rewrite Post

Generates post rewrites with AI in Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/rewrite-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/rewrite-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "post": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/rewrite-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "post": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `post` | string | yes | Post text to rewrite into variations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "message": "string",
      "post": "string",
      "status": "string",
      "variations": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Ayrshare error code. |
| `message` | string | Rewrite or error message. |
| `post` | string | Rewritten post text. |
| `status` | string | Rewrite status. |
| `variations` | array<string> | Generated text variations. |

## Native endpoint

Through the native Ayrshare API, this operation is `POST /generate/rewrite` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rewrite-post.md) for the provider-specific parameters and requirements.

