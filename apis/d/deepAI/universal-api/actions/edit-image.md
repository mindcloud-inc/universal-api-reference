# DeepAI: Edit Image

Creates an edited image from a prompt in DeepAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepAI/actions/edit-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeepAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepAI/actions/edit-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "https://example.com/image.jpg",
    "text": "Add a red sunset in the background"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepAI/actions/edit-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "https://example.com/image.jpg",
      "text": "Add a red sunset in the background"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image` | string | yes | The image URL or uploaded file to edit. Example: `https://example.com/image.jpg`. |
| `text` | string | yes | The editing instruction describing how to change the image. Example: `Add a red sunset in the background`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DeepAI API returns.

## Native endpoint

Through the native DeepAI API, this operation is `POST /image-editor` (base URL `https://api.deepai.org/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-image.md) for the provider-specific parameters and requirements.

