# Testomato: Project results

Retrieves project check results from Testomato.

```
POST https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testomato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes |  |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "failed": 1,
      "jobId": "string",
      "ok": 1,
      "project": {},
      "results": [
        {}
      ],
      "startedAt": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `failed` | number |  |
| `jobId` | string |  |
| `ok` | number |  |
| `project` | object |  |
| `results` | array<object> |  |
| `startedAt` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Testomato API, this operation is `GET /project/:ProjectId/job/:JobId/results` (base URL `https://testomato.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/project-results.md) for the provider-specific parameters and requirements.

