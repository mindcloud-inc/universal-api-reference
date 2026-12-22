# GAN.AI: List Avatar Videos

Retrieves avatar videos from your GAN.AI account.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-avatar-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-avatar-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-avatar-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `avatarId` | string | no |  |
| `avatarTitle` | string | no |  |
| `endDatetime` | string | no |  |
| `inferenceTitle` | string | no |  |
| `startDatetime` | string | no |  |
| `status` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarId": "string",
      "avatarTitle": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "inferenceId": "string",
      "inputText": "string",
      "status": "string",
      "thumbnail": "string",
      "title": "string",
      "video": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarId` | string | Avatar identifier. |
| `avatarTitle` | string | Avatar title. |
| `createdAt` | date | Creation timestamp. |
| `inferenceId` | string | Inference identifier. |
| `inputText` | string | Source input text. |
| `status` | string | Inference status. |
| `thumbnail` | string | Thumbnail URL. |
| `title` | string | Inference title. |
| `video` | string | Generated video URL. |

## Native endpoint

Through the native GAN.AI API, this operation is `GET /v1/avatars/list_inferences` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-avatar-videos.md) for the provider-specific parameters and requirements.

