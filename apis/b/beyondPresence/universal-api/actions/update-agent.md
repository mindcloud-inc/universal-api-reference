# Beyond Presence: Update Agent

Updates an existing agent in Beyond Presence.

```
POST https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/update-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beyond Presence `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/update-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/update-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `avatarId` | string | no |  |
| `greeting` | string | no |  |
| `id` | string | yes | Agent ID. |
| `language` | string | no |  |
| `maxSessionLengthMinutes` | string | no |  |
| `name` | string | no |  |
| `systemPrompt` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Beyond Presence API returns.

## Native endpoint

Through the native Beyond Presence API, this operation is `PATCH /v1/agents/:id` (base URL `https://api.bey.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-agent.md) for the provider-specific parameters and requirements.

