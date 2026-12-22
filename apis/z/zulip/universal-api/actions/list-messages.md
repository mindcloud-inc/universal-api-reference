# Zulip: List Messages

Retrieves messages from Zulip using specified filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/zulip/actions/list-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zulip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zulip/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zulip/actions/list-messages/run', {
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
| `anchor` | string | no | Where to anchor the message query, for example newest or a message ID. |
| `numAfter` | number | no | How many messages to return after the anchor. |
| `numBefore` | number | no | How many messages to return before the anchor. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anchor": 1,
      "found_anchor": true,
      "found_newest": true,
      "found_oldest": true,
      "history_limited": true,
      "messages": [
        {}
      ],
      "msg": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anchor` | number |  |
| `found_anchor` | boolean |  |
| `found_newest` | boolean |  |
| `found_oldest` | boolean |  |
| `history_limited` | boolean |  |
| `messages` | array<object> |  |
| `msg` | string |  |
| `result` | string |  |

## Native endpoint

Through the native Zulip API, this operation is `GET /messages` (base URL `{{credentials.site}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-messages.md) for the provider-specific parameters and requirements.

