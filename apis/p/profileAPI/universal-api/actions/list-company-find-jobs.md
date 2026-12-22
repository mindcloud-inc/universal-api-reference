# profileAPI: List Company Find Jobs

Retrieves company search jobs from profileAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/list-company-find-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a profileAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/list-company-find-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/list-company-find-jobs/run', {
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
| `status` | string | no | Optional job status filter. Current docs state list jobs supports filtering by status. Example: `completed`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": {
        "code": 1,
        "message": "string"
      },
      "jobId": "string",
      "progress": 1,
      "requestedAt": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error.code` | number |  |
| `error.message` | string |  |
| `jobId` | string |  |
| `progress` | number |  |
| `requestedAt` | date |  |
| `status` | string |  |

## Native endpoint

Through the native profileAPI API, this operation is `GET /companies/find/jobs` (base URL `https://api.profileapi.com/2024-03-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-find-jobs.md) for the provider-specific parameters and requirements.

