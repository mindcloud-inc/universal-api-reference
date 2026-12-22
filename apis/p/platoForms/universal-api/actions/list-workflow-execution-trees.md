# PlatoForms: List Workflow Execution Trees

Retrieves workflow execution trees from PlatoForms.

```
POST https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/list-workflow-execution-trees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PlatoForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/list-workflow-execution-trees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflow_identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/list-workflow-execution-trees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflow_identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflow_identifier` | string | yes |  |
| `page` | number | no | Page number |
| `results_per_page` | number | no | Items per page (max 100) |
| `status` | string | no | Filter by completion status |
| `sort` | string | no | Sort order |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "page": 1,
      "results_per_page": 1,
      "total_count": 1,
      "total_pages": 1,
      "total_steps": 1,
      "workflow_id": "string",
      "workflow_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `page` | number |  |
| `results_per_page` | number |  |
| `total_count` | number |  |
| `total_pages` | number |  |
| `total_steps` | number |  |
| `workflow_id` | string |  |
| `workflow_name` | string |  |

## Native endpoint

Through the native PlatoForms API, this operation is `GET /workflow/{{workflow_identifier}}/trees/` (base URL `https://api.platoforms.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflow-execution-trees.md) for the provider-specific parameters and requirements.

