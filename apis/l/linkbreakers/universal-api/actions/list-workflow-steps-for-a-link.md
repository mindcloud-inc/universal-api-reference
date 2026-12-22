# Linkbreakers: List Workflow Steps for a Link

Retrieves workflow steps for a link in Linkbreakers.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-workflow-steps-for-a-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkbreakers `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-workflow-steps-for-a-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": "https://example.com"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-workflow-steps-for-a-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": "https://example.com"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | string | yes | The ID of the link to list workflow steps for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPageToken": "string",
      "workflowSteps": [
        {
          "canvasPosition": {},
          "childStepIds": [
            "string"
          ],
          "createdAt": "string",
          "eventAction": "string",
          "id": "string",
          "kind": "string",
          "linkId": "https://example.com",
          "nodeType": "string",
          "parentStepIds": [
            "string"
          ],
          "payload": {},
          "updatedAt": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPageToken` | string |  |
| `workflowSteps` | array<object> | Workflow steps for the requested link. |
| `workflowSteps[].canvasPosition` | object |  |
| `workflowSteps[].childStepIds` | array<string> |  |
| `workflowSteps[].createdAt` | string |  |
| `workflowSteps[].eventAction` | string |  |
| `workflowSteps[].id` | string |  |
| `workflowSteps[].kind` | string |  |
| `workflowSteps[].linkId` | string |  |
| `workflowSteps[].nodeType` | string |  |
| `workflowSteps[].parentStepIds` | array<string> |  |
| `workflowSteps[].payload` | object |  |
| `workflowSteps[].updatedAt` | string |  |

## Native endpoint

Through the native Linkbreakers API, this operation is `GET /v1/links/:linkId/workflow-steps` (base URL `https://api.linkbreakers.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-workflow-steps-for-a-link.md) for the provider-specific parameters and requirements.

