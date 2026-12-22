# BuildBetter: List Calls by Date Range



```
POST https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/list-calls-by-date-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BuildBetter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/list-calls-by-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateFrom": "2026-01-01T00:00:00",
    "dateTo": "2026-01-31T23:59:59"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/list-calls-by-date-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateFrom": "2026-01-01T00:00:00",
      "dateTo": "2026-01-31T23:59:59"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | string | yes | Inclusive ISO timestamp for the start of the call window. Example: `2026-01-01T00:00:00`. |
| `dateTo` | string | yes | Inclusive ISO timestamp for the end of the call window. Example: `2026-01-31T23:59:59`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of calls to return. Default: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "display_ts": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "recorded_at": "2026-05-07T12:00:00.000Z",
      "short_summary": "string",
      "source": "string",
      "transcript_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `display_ts` | date | Display timestamp for the call. |
| `id` | string | BuildBetter call identifier. |
| `name` | string | Call title. |
| `recorded_at` | date | Recording timestamp. |
| `short_summary` | string | Brief AI summary. |
| `source` | string | Source system for the call. |
| `transcript_status` | string | Transcript processing status. |

## Native endpoint

Through the native BuildBetter API, this operation is `POST /graphql` (base URL `https://api.buildbetter.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calls-by-date-range.md) for the provider-specific parameters and requirements.

