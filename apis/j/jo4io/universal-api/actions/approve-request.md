# jo4.io: Approve Transfer Request



```
POST https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/approve-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a jo4.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/approve-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string",
    "transferType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/approve-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string",
      "transferType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes |  |
| `transferType` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": 1,
      "expiresAt": 1,
      "id": 1,
      "message": "string",
      "ownerEmail": "ava@example.com",
      "ownerId": 1,
      "requesterEmail": "ava@example.com",
      "requesterId": 1,
      "respondedAt": 1,
      "shortUrl": "https://example.com",
      "slug": "string",
      "status": "string",
      "transferType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | number |  |
| `expiresAt` | number |  |
| `id` | number |  |
| `message` | string |  |
| `ownerEmail` | string |  |
| `ownerId` | number |  |
| `requesterEmail` | string |  |
| `requesterId` | number |  |
| `respondedAt` | number |  |
| `shortUrl` | string |  |
| `slug` | string |  |
| `status` | string |  |
| `transferType` | string |  |

## Native endpoint

Through the native jo4.io API, this operation is `POST /protected/transfer-request/:slug/approve` (base URL `https://jo4-api.jo4.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/approve-request.md) for the provider-specific parameters and requirements.

