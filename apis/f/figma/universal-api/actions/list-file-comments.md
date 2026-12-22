# Figma: List File Comments

Retrieves comments from a Figma file.

```
POST https://connect.mindcloud.co/v2/universal/apps/figma/actions/list-file-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Figma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/figma/actions/list-file-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/figma/actions/list-file-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | Key of the Figma file. |
| `asMd` | boolean | no | When true, return comments as Markdown text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": [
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
| `comments` | array<object> |  |

## Native endpoint

Through the native Figma API, this operation is `GET /files/:key/comments` (base URL `https://api.figma.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-file-comments.md) for the provider-specific parameters and requirements.

