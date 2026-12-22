# Cakemail: Show Email Activity Logs

Retrieves email activity logs from Cakemail.

```
POST https://connect.mindcloud.co/v2/universal/apps/cakemail/actions/show-email-activity-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cakemail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cakemail/actions/show-email-activity-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "logType": "sent"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cakemail/actions/show-email-activity-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "logType": "sent"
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
| `logType` | string | yes | Email log type to retrieve. Use sent, bounce, clickthru, open, unsubscribe, resubscribe, spam, global_unsubscribe, or all. Cakemail currently returns an upstream 500 for all on this tenant; sent is the safe default. Default: `sent`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cakemail API returns.

## Native endpoint

Through the native Cakemail API, this operation is `GET /logs/emails` (base URL `https://api.cakemail.dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/show-email-activity-logs.md) for the provider-specific parameters and requirements.

