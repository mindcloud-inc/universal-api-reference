# OneHash: Get Conversation Reporting Events

Retrieves conversation reporting events from OneHash.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneHash/actions/get-conversation-reporting-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneHash `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneHash/actions/get-conversation-reporting-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneHash/actions/get-conversation-reporting-events/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | no | The OneHash account ID. |
| `conversationId` | string | no | The conversation ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OneHash API returns.

## Native endpoint

Through the native OneHash API, this operation is `GET /api/v1/accounts/:accountId/conversations/:conversationId/reporting_events` (base URL `https://chat.onehash.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation-reporting-events.md) for the provider-specific parameters and requirements.

