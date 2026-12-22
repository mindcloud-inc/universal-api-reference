# Parallel Web Systems: Retrieve FindAll Run Status



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-find-all-run-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-find-all-run-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "findallId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-find-all-run-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "findallId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `findallId` | string | yes | The Parallel FindAll run ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "findall_id": "string",
      "generator": "string",
      "modified_at": "2026-05-07T12:00:00.000Z",
      "status": {
        "is_active": true,
        "metrics": {
          "generated_candidates_count": 1,
          "matched_candidates_count": 1
        },
        "status": "string",
        "termination_reason": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | FindAll run creation timestamp. |
| `findall_id` | string | FindAll run identifier. |
| `generator` | string | Candidate generator. |
| `modified_at` | date | Last FindAll run update timestamp. |
| `status.is_active` | boolean | Whether the FindAll run is active. |
| `status.metrics.generated_candidates_count` | number | Generated candidate count. |
| `status.metrics.matched_candidates_count` | number | Matched candidate count. |
| `status.status` | string | FindAll run status. |
| `status.termination_reason` | string | Termination reason when present. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1beta/findall/runs/:findall_id` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-find-all-run-status.md) for the provider-specific parameters and requirements.

