# SMS.to: List Campaigns

Retrieves sent SMS campaigns from SMS.to.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSto/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS.to `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSto/actions/list-campaigns/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSto/actions/list-campaigns/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | The number of campaigns per page. Default: `100`. |
| `page` | number | no | The page number. Default: `1`. |
| `search` | string | no | Keywords to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callbackUrl": "https://example.com",
      "canceledAt": "string",
      "createdAt": "string",
      "deliveredMessages": 1,
      "estimatedCost": 1,
      "failedMessages": 1,
      "id": "string",
      "isApi": 1,
      "listId": 1,
      "message": "string",
      "pendingMessages": 1,
      "scheduledFor": "string",
      "senderId": "string",
      "sentMessages": 1,
      "smsCount": 1,
      "status": "string",
      "type": "string",
      "updatedAt": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackUrl` | string |  |
| `canceledAt` | string |  |
| `createdAt` | string |  |
| `deliveredMessages` | number |  |
| `estimatedCost` | number |  |
| `failedMessages` | number |  |
| `id` | string |  |
| `isApi` | number |  |
| `listId` | number |  |
| `message` | string |  |
| `pendingMessages` | number |  |
| `scheduledFor` | string |  |
| `senderId` | string |  |
| `sentMessages` | number |  |
| `smsCount` | number |  |
| `status` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native SMS.to API, this operation is `GET /v2/campaigns` (base URL `https://api.sms.to`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

