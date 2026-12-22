# Chatvolt AI: List CRM Conversation Logs

Retrieves CRM conversation logs from Chatvolt AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/crm-conversation-log-list-crm-conversation-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatvolt AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/crm-conversation-log-list-crm-conversation-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/crm-conversation-log-list-crm-conversation-logs/run', {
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
| `conversationId` | string | no | Filter logs by a specific Conversation ID. |
| `scenarioId` | string | no | Filter logs by a specific CRM Scenario ID. |
| `stepId` | string | no | Filter logs by a specific CRM Step ID. |
| `status` | string | no | Filter logs by status. |
| `page` | number | no | Page number for pagination. |
| `limit` | number | no | Number of logs per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        "string"
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array | Data. |
| `pagination` | object | Pagination. |

## Native endpoint

Through the native Chatvolt AI API, this operation is `GET /crm/conversationLog` (base URL `https://api.chatvolt.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/crm-conversation-log-list-crm-conversation-logs.md) for the provider-specific parameters and requirements.

