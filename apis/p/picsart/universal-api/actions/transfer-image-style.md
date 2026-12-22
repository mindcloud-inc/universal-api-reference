# Picsart: Transfer Image Style

Creates an image with transferred style in Picsart.

```
POST https://connect.mindcloud.co/v2/universal/apps/picsart/actions/transfer-image-style/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picsart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picsart/actions/transfer-image-style/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageUrl": "https://pastatic.picsart.com/31399405932227146498.png",
    "referenceImageUrl": "https://cdn.picsart.io/8dee3d34-e90a-4787-a1b4-ed73c4741ee7.jpg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picsart/actions/transfer-image-style/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageUrl": "https://pastatic.picsart.com/31399405932227146498.png",
      "referenceImageUrl": "https://cdn.picsart.io/8dee3d34-e90a-4787-a1b4-ed73c4741ee7.jpg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageUrl` | string | yes | Source image URL. Example: `https://pastatic.picsart.com/31399405932227146498.png`. |
| `referenceImageUrl` | string | yes | Reference image URL to transfer style from. Example: `https://cdn.picsart.io/8dee3d34-e90a-4787-a1b4-ed73c4741ee7.jpg`. |
| `level` | string | no | Choose one of the supported style intensity levels. Example: `l3`. |
| `format` | string | no | Optional output image format. Example: `JPG`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "id": "string",
        "url": "https://example.com"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.id` | string |  |
| `data.url` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Picsart API, this operation is `POST /tools/1.0/styletransfer` (base URL `https://api.picsart.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transfer-image-style.md) for the provider-specific parameters and requirements.

