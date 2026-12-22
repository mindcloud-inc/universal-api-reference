# ChatBot: Update User Entity

Updates an existing user entity in ChatBot.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/update-user-entity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/update-user-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ID": "58ee2e085d033800059a3f7f",
    "name": "Codex Updated Entity 2026-03-18",
    "entries[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/update-user-entity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ID": "58ee2e085d033800059a3f7f",
      "name": "Codex Updated Entity 2026-03-18",
      "entries[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | string | yes | ChatBot entity id. Example: `58ee2e085d033800059a3f7f`. |
| `name` | string | yes | Updated entity name. Example: `Codex Updated Entity 2026-03-18`. |
| `entries[]` | array<object> | yes | Updated entity entries array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": {},
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | object |  |
| `timestamp` | date |  |

## Native endpoint

Through the native ChatBot API, this operation is `PUT /entities/:ID` (base URL `https://api.chatbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-entity.md) for the provider-specific parameters and requirements.

