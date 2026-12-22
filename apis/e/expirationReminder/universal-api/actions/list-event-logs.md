# Expiration Reminder: List Event Logs

Retrieves event logs from Expiration Reminder.

```
POST https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/list-event-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expiration Reminder `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/list-event-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/list-event-logs/run', {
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
      "created": "string",
      "description": "string",
      "details": "string",
      "id": "string",
      "relatedEntities": [
        {}
      ],
      "typeId": 1,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `description` | string |  |
| `details` | string |  |
| `id` | string |  |
| `relatedEntities` | array<object> |  |
| `typeId` | number |  |
| `user` | object |  |

## Native endpoint

Through the native Expiration Reminder API, this operation is `GET /v1/eventlogs` (base URL `https://api.expirationreminder.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-logs.md) for the provider-specific parameters and requirements.

