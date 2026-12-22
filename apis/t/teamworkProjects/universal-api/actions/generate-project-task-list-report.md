# Teamwork Projects: Generate Project Task List Report

Generates a project task list report in Teamwork Projects.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/generate-project-task-list-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamwork Projects `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/generate-project-task-list-report/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/generate-project-task-list-report/run', {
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
| `projectId` | number | yes | Teamwork project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "html": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `html` | string | HTML task list report content returned by Teamwork. |

## Native endpoint

Through the native Teamwork Projects API, this operation is `GET /projects/{{projectId}}/tasklists.html` (base URL `{{credentials.accessTokenRequest.installation.apiEndPoint}}projects/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-project-task-list-report.md) for the provider-specific parameters and requirements.

