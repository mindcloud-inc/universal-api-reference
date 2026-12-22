# CircleCI: Get Project Job Details



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-project-job-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-project-job-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-project-job-details/run', {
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
| `job_number` | string | no | Job number within the project. |
| `projectSlug` | string | no | Project slug in the form vcs/org/repo. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "jobNumber": 1,
      "name": "Ava Chen",
      "startedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `jobNumber` | number |  |
| `name` | string |  |
| `startedAt` | date |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `GET /project/:project_slug/job/:job_number` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-job-details.md) for the provider-specific parameters and requirements.

