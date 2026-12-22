# Workday: List Time Tracking Workers

List workers from Workday Time Tracking with optional search, organization visibility filtering, and pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/workday/actions/list-time-tracking-workers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workday `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workday/actions/list-time-tracking-workers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workday/actions/list-time-tracking-workers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `search` | string | no | Search workers by name or worker ID. The search is case-insensitive. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterByOrgVisibility` | boolean | no | Only return workers whose supervisory organizations are visible to the processing user. |
| `includeTerminatedWorkers` | boolean | no | Include terminated workers in the output. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalJobs": [
        {}
      ],
      "descriptor": "string",
      "id": "string",
      "person": {},
      "primaryJob": {},
      "workerId": "string",
      "workerType": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalJobs` | array<object> | Additional job assignments when present. |
| `descriptor` | string | The display name of the worker. |
| `id` | string | The Workday ID of the worker. |
| `person` | object | Basic person contact information. |
| `primaryJob` | object | Current primary job details. |
| `workerId` | string | The worker ID. |
| `workerType` | object | Worker type details. |

## Native endpoint

Through the native Workday API, this operation is `GET workers` (base URL `{{credentials.restAPIBaseURL}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-time-tracking-workers.md) for the provider-specific parameters and requirements.

