# CompanyCam: Get Video

Returns details for a single video.

```
POST https://connect.mindcloud.co/v2/universal/apps/companyCam/actions/get-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CompanyCam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyCam/actions/get-video/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companyCam/actions/get-video/run', {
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
| `id` | string | yes | ID of the Video |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capturedAt": "2026-05-07T12:00:00.000Z",
      "companyId": "string",
      "coordinates": {
        "lat": 1,
        "lon": 1
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creatorId": "string",
      "creatorName": "Ava Chen",
      "creatorType": "string",
      "duration": 1,
      "format": "string",
      "id": "string",
      "internal": true,
      "playbackUrl": "https://example.com",
      "projectId": "string",
      "status": "string",
      "thumbnailUrls": {
        "large": "https://example.com",
        "medium": "https://example.com",
        "small": "https://example.com"
      },
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capturedAt` | date |  |
| `companyId` | string |  |
| `coordinates.lat` | number |  |
| `coordinates.lon` | number |  |
| `createdAt` | date |  |
| `creatorId` | string |  |
| `creatorName` | string |  |
| `creatorType` | string |  |
| `duration` | number |  |
| `format` | string |  |
| `id` | string |  |
| `internal` | boolean |  |
| `playbackUrl` | string |  |
| `projectId` | string |  |
| `status` | string |  |
| `thumbnailUrls.large` | string |  |
| `thumbnailUrls.medium` | string |  |
| `thumbnailUrls.small` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native CompanyCam API, this operation is `GET videos/:id` (base URL `https://api.companycam.com/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video.md) for the provider-specific parameters and requirements.

