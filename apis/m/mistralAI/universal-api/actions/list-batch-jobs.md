# Mistral AI: List Batch Jobs

Retrieves batch jobs from Mistral AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/list-batch-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mistral AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/list-batch-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/list-batch-jobs/run', {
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
| `model` | string | no | Optional model filter. |
| `agentId` | string | no | Optional agent filter. |
| `metadata` | object | no | Optional metadata filter object. |
| `createdAfter` | string | no | Only return jobs created after this timestamp. |
| `createdByMe` | boolean | no | Only return jobs created by the current user. |
| `status[]` | array<string> | no | Optional batch job status filter list. |
| `orderBy` | string | no | Sort order for batch jobs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "object": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `object` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Mistral AI API, this operation is `GET /v1/batch/jobs` (base URL `https://api.mistral.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-batch-jobs.md) for the provider-specific parameters and requirements.

