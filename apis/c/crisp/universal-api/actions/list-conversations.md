# Crisp: List Conversations

Retrieves conversations from Crisp.

```
POST https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crisp `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-conversations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string"
    },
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
| `websiteId` | string | yes | The website identifier. |
| `pageNumber` | number | no | Page number for conversations paging. Default: `1`. |
| `perPage` | number | no | Page size for conversations paging (between 20 and 50, defaults to 20). Default: `20`. |
| `searchQuery` | string | no | Search query in conversations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": {},
      "assigned": {},
      "availability": "string",
      "inboxId": "string",
      "isBlocked": true,
      "isVerified": true,
      "meta": {},
      "peopleId": "string",
      "sessionId": "string",
      "state": "string",
      "status": 1,
      "unread": {},
      "websiteId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | object |  |
| `assigned` | object |  |
| `availability` | string |  |
| `inboxId` | string |  |
| `isBlocked` | boolean |  |
| `isVerified` | boolean |  |
| `meta` | object |  |
| `peopleId` | string |  |
| `sessionId` | string |  |
| `state` | string |  |
| `status` | number |  |
| `unread` | object |  |
| `websiteId` | string |  |

## Native endpoint

Through the native Crisp API, this operation is `GET /website/:website_id/conversations/:page_number` (base URL `https://api.crisp.chat/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-conversations.md) for the provider-specific parameters and requirements.

