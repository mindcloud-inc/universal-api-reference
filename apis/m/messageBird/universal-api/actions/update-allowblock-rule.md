# MessageBird: Update Allow/Block Rule



```
POST https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/update-allowblock-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MessageBird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/update-allowblock-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "allowBlockRuleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/update-allowblock-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "allowBlockRuleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The Bird workspace ID that owns the allow/block rule. |
| `allowBlockRuleId` | string | yes | The Bird allow/block rule ID to update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "id": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "value": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | The category of the AllowBlockRule. |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `id` | string |  |
| `type` | string | The type of the AllowBlockRule. |
| `updatedAt` | date |  |
| `updatedBy` | string |  |
| `value` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native MessageBird API, this operation is `PATCH /workspaces/:workspaceId/conversation-allowblock-rules/:allowBlockRuleId` (base URL `https://api.bird.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-allowblock-rule.md) for the provider-specific parameters and requirements.

