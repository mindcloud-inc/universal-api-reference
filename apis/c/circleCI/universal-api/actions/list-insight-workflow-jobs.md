# CircleCI: List Insight Workflow Jobs



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-insight-workflow-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-insight-workflow-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-insight-workflow-jobs/run', {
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
      "durationMetrics": {},
      "name": "Ava Chen",
      "status": "string",
      "successRate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `durationMetrics` | object |  |
| `name` | string |  |
| `status` | string |  |
| `successRate` | number |  |

## Native endpoint

Through the native CircleCI API, this operation is `GET /insights/:project_slug/workflows/:workflow_name/jobs` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-insight-workflow-jobs.md) for the provider-specific parameters and requirements.

