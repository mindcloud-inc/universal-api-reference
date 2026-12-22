# Social Intents: List Chats By Timezone

Retrieves chats from Social Intents by timezone.

```
POST https://connect.mindcloud.co/v2/universal/apps/socialIntents/actions/list-chats-by-timezone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Social Intents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socialIntents/actions/list-chats-by-timezone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timezone": "America/New_York"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socialIntents/actions/list-chats-by-timezone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timezone": "America/New_York"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timezone` | string | yes | Filter chats by timezone. Example: `America/New_York`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Social Intents API returns.

## Native endpoint

Through the native Social Intents API, this operation is `GET /chats` (base URL `https://www.socialintents.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chats-by-timezone.md) for the provider-specific parameters and requirements.

