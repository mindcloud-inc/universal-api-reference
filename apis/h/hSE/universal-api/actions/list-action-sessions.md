# 4HSE: List Action Sessions

Retrieves action sessions from 4HSE.

```
POST https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-action-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 4HSE `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-action-sessions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-action-sessions/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "actionId": "string",
      "actionName": "Ava Chen",
      "actionSessionId": "string",
      "actionType": "string",
      "dateBegin": "2026-05-07T12:00:00.000Z",
      "dateExpire": "2026-05-07T12:00:00.000Z",
      "officeName": "Ava Chen",
      "permission": "string",
      "subtenantId": "string",
      "tenantId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionId` | string | Action identifier |
| `actionName` | string | Action name |
| `actionSessionId` | string | Action session identifier |
| `actionType` | string | Action type |
| `dateBegin` | date | Session start date |
| `dateExpire` | date | Session end date |
| `officeName` | string | Office name |
| `permission` | string | Permission level |
| `subtenantId` | string | Office identifier |
| `tenantId` | string | Project identifier |

## Native endpoint

Through the native 4HSE API, this operation is `POST /v2/action-session/index` (base URL `https://service.4hse.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-action-sessions.md) for the provider-specific parameters and requirements.

