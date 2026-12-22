# eGain: Update Account

Updates an existing account in eGain.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGain/actions/update-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGain/actions/update-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "active": true,
    "address": "string",
    "channel.id": "string",
    "chatConfigurations.entryPoint.id": "string",
    "chatConfigurations.orchestration.id": "string",
    "chatConfigurations.timeout": 1,
    "id": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGain/actions/update-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "active": true,
      "address": "string",
      "channel.id": "string",
      "chatConfigurations.entryPoint.id": "string",
      "chatConfigurations.orchestration.id": "string",
      "chatConfigurations.timeout": 1,
      "id": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `active` | boolean | yes | Whether account is active. |
| `address` | string | yes | Account address. |
| `channel.id` | string | yes | Channel ID. |
| `chatConfigurations.defaultLanguage` | string | no | Default language. |
| `chatConfigurations.entryPoint.id` | string | yes | Entry point ID. |
| `chatConfigurations.orchestration.id` | string | yes | Orchestration ID. |
| `chatConfigurations.timeout` | number | yes | Chat timeout. |
| `description` | string | no | Account description. |
| `id` | string | yes | Account ID. |
| `name` | string | yes | Account name. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native eGain API returns.

## Native endpoint

Through the native eGain API, this operation is `PUT /accounts/:id` (base URL `https://api.ai.egain.cloud/conversation/conversationmgr/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-account.md) for the provider-specific parameters and requirements.

