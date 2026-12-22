# AltTextify: Delete Image

Deletes an image from AltTextify by asset ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/delete-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AltTextify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/delete-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/delete-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetId` | string | yes | The AltTextify asset ID of the image to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alt_text": [
        "string"
      ],
      "asset_id": "string",
      "created_date": "2026-05-07T12:00:00.000Z",
      "image_source": "string",
      "status": "string",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alt_text` | array<string> |  |
| `asset_id` | string |  |
| `created_date` | date |  |
| `image_source` | string |  |
| `status` | string |  |
| `tag` | string |  |

## Native endpoint

Through the native AltTextify API, this operation is `DELETE /image/:asset_id` (base URL `https://api.alttextify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-image.md) for the provider-specific parameters and requirements.

