# SVAHNAR: Delete Agent

Deletes an existing agent from SVAHNAR.

```
POST https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/delete-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SVAHNAR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/delete-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/delete-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes | The unique identifier of the agent to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted_id": "string",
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
| `deleted_id` | string | ID of the agent that was successfully deleted. |
| `message` | string | Summary of the deletion operation. |
| `request_metadata` | object | Response metadata including the request ID. |

## Native endpoint

Through the native SVAHNAR API, this operation is `DELETE /v1/agents/delete` (base URL `https://api.svahnar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-agent.md) for the provider-specific parameters and requirements.

