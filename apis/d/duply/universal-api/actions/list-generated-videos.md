# Duply: List Generated Videos

Retrieves your generated videos from Duply.

```
POST https://connect.mindcloud.co/v2/universal/apps/duply/actions/list-generated-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Duply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/duply/actions/list-generated-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/duply/actions/list-generated-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "generatedIdOld": "string",
      "generateFormatId": 1,
      "generateTypeId": 1,
      "id": "string",
      "note": {},
      "progress": "string",
      "requestName": "Ava Chen",
      "source": "string",
      "status": {},
      "templateId": "string",
      "total": {},
      "type": {},
      "updated": "2026-05-07T12:00:00.000Z",
      "userApiId": "string",
      "userId": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `generatedIdOld` | string |  |
| `generateFormatId` | number |  |
| `generateTypeId` | number |  |
| `id` | string |  |
| `note` | object |  |
| `progress` | string |  |
| `requestName` | string |  |
| `source` | string |  |
| `status` | object |  |
| `templateId` | string |  |
| `total` | object |  |
| `type` | object |  |
| `updated` | date |  |
| `userApiId` | string |  |
| `userId` | object |  |

## Native endpoint

Through the native Duply API, this operation is `GET /generate-video/` (base URL `https://gen.duply.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-generated-videos.md) for the provider-specific parameters and requirements.

