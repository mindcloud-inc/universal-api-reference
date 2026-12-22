# GAN.AI: Get Avatar Details

Retrieves details for an avatar in GAN.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-avatar-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-avatar-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "avatarId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-avatar-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "avatarId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `avatarId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarId": "string",
      "avatarMetadata": {
        "avatarType": "string",
        "frameBoundingBoxesS3Key": "string",
        "isSoraGen": true,
        "maximalBoundingBox": "string",
        "sourceAvatarId": "string",
        "thumbnailDimension": "string",
        "videoDimension": "string"
      },
      "avatarType": "string",
      "avatarVerificationFailureMetadata": "string",
      "backendCheckResults": "string",
      "baseVideo": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "maximalBoundingBox": "string",
      "status": "string",
      "thumbnail": "string",
      "thumbnails": {
        "defaultAlphaMask": "string",
        "defaultBasic": "string",
        "defaultNoBg": "string",
        "landscapeAlphaMask": "string",
        "landscapeBasic": "string",
        "landscapeNoBg": "string",
        "portraitAlphaMask": "string",
        "portraitBasic": "string",
        "portraitNoBg": "string"
      },
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarId` | string |  |
| `avatarMetadata.avatarType` | string |  |
| `avatarMetadata.frameBoundingBoxesS3Key` | string |  |
| `avatarMetadata.isSoraGen` | boolean |  |
| `avatarMetadata.maximalBoundingBox` | string |  |
| `avatarMetadata.sourceAvatarId` | string |  |
| `avatarMetadata.thumbnailDimension` | string |  |
| `avatarMetadata.videoDimension` | string |  |
| `avatarType` | string |  |
| `avatarVerificationFailureMetadata` | string |  |
| `backendCheckResults` | string |  |
| `baseVideo` | string |  |
| `createdAt` | date |  |
| `maximalBoundingBox` | string |  |
| `status` | string |  |
| `thumbnail` | string |  |
| `thumbnails.defaultAlphaMask` | string |  |
| `thumbnails.defaultBasic` | string |  |
| `thumbnails.defaultNoBg` | string |  |
| `thumbnails.landscapeAlphaMask` | string |  |
| `thumbnails.landscapeBasic` | string |  |
| `thumbnails.landscapeNoBg` | string |  |
| `thumbnails.portraitAlphaMask` | string |  |
| `thumbnails.portraitBasic` | string |  |
| `thumbnails.portraitNoBg` | string |  |
| `title` | string |  |

## Native endpoint

Through the native GAN.AI API, this operation is `GET /v1/avatars/avatar_details` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-avatar-details.md) for the provider-specific parameters and requirements.

