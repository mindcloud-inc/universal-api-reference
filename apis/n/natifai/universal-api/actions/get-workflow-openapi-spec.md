# Natif.ai: Get Workflow OpenAPI Spec

Retrieves the OpenAPI spec for a Natif.ai workflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/get-workflow-openapi-spec/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/get-workflow-openapi-spec/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/get-workflow-openapi-spec/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | string | yes | Workflow identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "components": {},
      "info": {},
      "openapi": "string",
      "paths": {},
      "security": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `components` | object |  |
| `info` | object |  |
| `openapi` | string |  |
| `paths` | object |  |
| `security` | array<object> |  |

## Native endpoint

Through the native Natif.ai API, this operation is `GET /processing/[:workflowId]/openapi` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-openapi-spec.md) for the provider-specific parameters and requirements.

