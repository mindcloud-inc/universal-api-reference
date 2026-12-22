# Chatvolt AI: Update Media

Updates a media in Chatvolt AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/artifacts-media-update/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatvolt AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/artifacts-media-update/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/artifacts-media-update/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `name` | string | no | Name for application/json requests. |
| `altDescription` | string | no | AltDescription for application/json requests. |
| `isActive` | boolean | no | IsActive for application/json requests. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "altDescription": "string",
      "createdAt": "string",
      "id": "string",
      "isActive": true,
      "mediaType": "string",
      "name": "Ava Chen",
      "s3Url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `altDescription` | string | AltDescription. |
| `createdAt` | string | CreatedAt. |
| `id` | string | Id. |
| `isActive` | boolean | IsActive. |
| `mediaType` | string | MediaType. |
| `name` | string | Name. |
| `s3Url` | string | S3Url. |

## Native endpoint

Through the native Chatvolt AI API, this operation is `PATCH /artifacts/media/{id}` (base URL `https://api.chatvolt.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/artifacts-media-update.md) for the provider-specific parameters and requirements.

