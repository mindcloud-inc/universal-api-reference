# SVAHNAR: Delete Multiple Agents

Deletes multiple agents from SVAHNAR.

```
POST https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/delete-multiple-agents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SVAHNAR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/delete-multiple-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/delete-multiple-agents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentIds[]` | array<string> | yes | The list of agent IDs to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted_ids": [
        "string"
      ],
      "error_details": [
        {}
      ],
      "message": "string",
      "request_metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted_ids` | array<string> | IDs of the agents that were successfully deleted. |
| `error_details` | array<object> | Per-agent failure details when deletion is only partially successful. |
| `message` | string | Summary of the bulk deletion operation. |
| `request_metadata` | object | Response metadata including the request ID. |

## Native endpoint

Through the native SVAHNAR API, this operation is `DELETE /v1/agents/bulk-delete` (base URL `https://api.svahnar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-multiple-agents.md) for the provider-specific parameters and requirements.

