# Leiga: List Project Workflows

Retrieves workflows for a project in Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-workflows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultValue": true,
      "id": 1,
      "issueTypes": [
        {}
      ],
      "states": [
        {}
      ],
      "workflowDesc": "string",
      "workflowName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultValue` | boolean | Whether this is the default workflow. |
| `id` | number | Workflow ID. |
| `issueTypes` | array<object> | Related issue types. |
| `states` | array<object> | Workflow states. |
| `workflowDesc` | string | Workflow description. |
| `workflowName` | string | Workflow name. |

## Native endpoint

Through the native Leiga API, this operation is `POST /workflow/list` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-workflows.md) for the provider-specific parameters and requirements.

