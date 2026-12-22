# CircleCI: List Insight Workflow Test Metrics



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-insight-workflow-test-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-insight-workflow-test-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-insight-workflow-test-metrics/run', {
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
| `projectSlug` | string | no | Project slug in the form vcs/org/repo. |
| `workflow_name` | string | no | Workflow name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "name": "Ava Chen",
      "result": "string",
      "runTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `name` | string |  |
| `result` | string |  |
| `runTime` | number |  |

## Native endpoint

Through the native CircleCI API, this operation is `GET /insights/:project_slug/workflows/:workflow_name/test-metrics` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-insight-workflow-test-metrics.md) for the provider-specific parameters and requirements.

