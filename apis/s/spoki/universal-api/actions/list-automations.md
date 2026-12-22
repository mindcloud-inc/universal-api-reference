# Spoki: List Automations

Lists and searches automations for the authenticated account.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-automations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoki `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-automations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-automations/run', {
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
      "automationGroups": [
        {}
      ],
      "createdDatetime": "2026-05-07T12:00:00.000Z",
      "firstMessageText": "string",
      "id": 1,
      "isActive": true,
      "isFavorite": true,
      "name": "Ava Chen",
      "updatedDatetime": "2026-05-07T12:00:00.000Z",
      "updatedUser": {},
      "webhookSet": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `automationGroups` | array<object> |  |
| `createdDatetime` | date |  |
| `firstMessageText` | string |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `isFavorite` | boolean |  |
| `name` | string |  |
| `updatedDatetime` | date |  |
| `updatedUser` | object |  |
| `webhookSet` | array<object> |  |

## Native endpoint

Through the native Spoki API, this operation is `GET /automations/` (base URL `https://api.spoki.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-automations.md) for the provider-specific parameters and requirements.

