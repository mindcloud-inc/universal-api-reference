# Docubee: List Workflows

Retrieves workflows from Docubee.

```
POST https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docubee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-workflows/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "instanceCount": 1,
      "name": "Ava Chen",
      "runningInstances": 1,
      "state": "string",
      "templateId": "string",
      "tenantId": "string",
      "wfModelId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | The workflow template description. |
| `instanceCount` | number | The number of instances created from this template. |
| `name` | string | The workflow template name. |
| `runningInstances` | number | The number of running instances for this template. |
| `state` | string | The workflow template state. |
| `templateId` | string | The workflow template ID. |
| `tenantId` | string | The Docubee tenant ID. |
| `wfModelId` | string | The workflow model ID. |

## Native endpoint

Through the native Docubee API, this operation is `GET /workflowTemplates` (base URL `https://docubee.app/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflows.md) for the provider-specific parameters and requirements.

