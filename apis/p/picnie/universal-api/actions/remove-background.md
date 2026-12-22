# Picnie: Remove Background

Creates a background-removed image in Picnie.

```
POST https://connect.mindcloud.co/v2/universal/apps/picnie/actions/remove-background/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picnie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/remove-background/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "imageUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picnie/actions/remove-background/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "imageUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project ID that will own the output image. |
| `imageUrl` | string | yes | Image URL to remove the background from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "imageUrl": "https://example.com",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | boolean |  |
| `imageUrl` | string |  |
| `message` | string |  |

## Native endpoint

Through the native Picnie API, this operation is `POST /remove-background` (base URL `https://picnie.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-background.md) for the provider-specific parameters and requirements.

