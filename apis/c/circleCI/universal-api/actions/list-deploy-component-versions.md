# CircleCI: List Deploy Component Versions



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-deploy-component-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-deploy-component-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-deploy-component-versions/run', {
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
| `component_id` | string | no | The deploy component ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "environmentId": "string",
      "isLive": true,
      "jobId": "string",
      "jobNumber": 1,
      "lastDeployedAt": "string",
      "name": "Ava Chen",
      "namespace": "Ava Chen",
      "pipelineId": "string",
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `environmentId` | string |  |
| `isLive` | boolean |  |
| `jobId` | string |  |
| `jobNumber` | number |  |
| `lastDeployedAt` | string |  |
| `name` | string |  |
| `namespace` | string |  |
| `pipelineId` | string |  |
| `workflowId` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `GET /deploy/components/:component_id/versions` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deploy-component-versions.md) for the provider-specific parameters and requirements.

