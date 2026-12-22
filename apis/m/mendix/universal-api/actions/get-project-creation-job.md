# Mendix: Get Project Creation Job

Retrieves a project creation job status from Mendix.

```
POST https://connect.mindcloud.co/v2/universal/apps/mendix/actions/get-project-creation-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendix/actions/get-project-creation-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "3f2ea9c5-1ad5-4ef8-8926-9aa4d7dd49df"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendix/actions/get-project-creation-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "3f2ea9c5-1ad5-4ef8-8926-9aa4d7dd49df"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The unique identifier of a project creation job. Example: `3f2ea9c5-1ad5-4ef8-8926-9aa4d7dd49df`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorMessage": "string",
      "projectId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorMessage` | string | Error message when the project creation job has failed. |
| `projectId` | string | Identifier of the newly created project. |
| `status` | string | Status of the project creation job. |

## Native endpoint

Through the native Mendix API, this operation is `GET /projects/jobs/:jobId` (base URL `https://projects-api.home.mendix.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-creation-job.md) for the provider-specific parameters and requirements.

