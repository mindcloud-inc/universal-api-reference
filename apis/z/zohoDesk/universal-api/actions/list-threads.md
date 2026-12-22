# Zoho Desk: List Threads



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-threads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-threads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-threads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketId` | string | yes | The Zoho Desk ticket ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachmentCount": "string",
      "author": {},
      "canReply": true,
      "channel": "string",
      "contentType": "string",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "direction": "string",
      "hasAttach": true,
      "id": "string",
      "isDescriptionThread": true,
      "status": "string",
      "summary": "string",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachmentCount` | string |  |
| `author` | object |  |
| `canReply` | boolean |  |
| `channel` | string |  |
| `contentType` | string |  |
| `createdTime` | date |  |
| `direction` | string |  |
| `hasAttach` | boolean |  |
| `id` | string |  |
| `isDescriptionThread` | boolean |  |
| `status` | string |  |
| `summary` | string |  |
| `visibility` | string |  |

## Native endpoint

Through the native Zoho Desk API, this operation is `GET /tickets/[:ticketId]/threads` (base URL `https://desk.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-threads.md) for the provider-specific parameters and requirements.

