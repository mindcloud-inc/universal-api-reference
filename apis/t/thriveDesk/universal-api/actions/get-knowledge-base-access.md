# ThriveDesk: Get Knowledge Base Access



```
POST https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-knowledge-base-access/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThriveDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-knowledge-base-access/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgebaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-knowledge-base-access/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgebaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgebaseId` | string | yes | The knowledge base ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "id": "string",
      "message": "string",
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Raw response payload. |
| `id` | string | Knowledge Base Access identifier when returned. |
| `message` | string | Provider response message when returned. |
| `name` | string | Knowledge Base Access name when returned. |
| `status` | string | Knowledge Base Access status when returned. |

## Native endpoint

Through the native ThriveDesk API, this operation is `GET /v1/knowledgebases/{{knowledgebaseId}}/access` (base URL `https://api.thrivedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-knowledge-base-access.md) for the provider-specific parameters and requirements.

