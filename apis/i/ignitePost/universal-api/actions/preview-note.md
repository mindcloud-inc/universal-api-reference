# IgnitePost: Preview Note

Retrieves preview image URLs for a note in IgnitePost.

```
POST https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/preview-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IgnitePost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/preview-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "font": "string",
    "message": "string",
    "image": "string",
    "imageInside": "string",
    "imageBackside": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/preview-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "font": "string",
      "message": "string",
      "image": "string",
      "imageInside": "string",
      "imageBackside": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `font` | string | yes | IgnitePOST font key from the List Fonts action. |
| `message` | string | yes | Handwritten message content, up to 450 characters. |
| `image` | string | yes | Front image key from List Default Images or a public image URL. |
| `imageInside` | string | yes | A stock image key or image URL for the card interior. |
| `imageBackside` | string | yes | A stock image key or image URL for the card back. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backsideImage": "string",
      "front": "string",
      "inside": "string",
      "insideImage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backsideImage` | string | Preview image URL for the back of the card. |
| `front` | string | Preview image URL for the front of the card. |
| `inside` | string | Preview image URL for the inside handwritten message. |
| `insideImage` | string | Preview image URL for the inside image panel. |

## Native endpoint

Through the native IgnitePost API, this operation is `POST /preview` (base URL `https://dashboard.ignitepost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-note.md) for the provider-specific parameters and requirements.

