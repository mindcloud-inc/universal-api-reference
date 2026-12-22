# GAN.AI: Get Photo Avatar Details

Retrieves details for a photo avatar in GAN.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-photo-avatar-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-photo-avatar-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "photoAvatarId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-photo-avatar-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "photoAvatarId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `photoAvatarId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseImage": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "photoAvatarId": "string",
      "status": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseImage` | string |  |
| `createdAt` | date |  |
| `photoAvatarId` | string |  |
| `status` | string |  |
| `title` | string |  |

## Native endpoint

Through the native GAN.AI API, this operation is `GET /v1/photo_avatars/details` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-photo-avatar-details.md) for the provider-specific parameters and requirements.

