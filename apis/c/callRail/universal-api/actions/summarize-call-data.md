# CallRail: Summarize Call Data

Retrieves call summary data from CallRail.

```
POST https://connect.mindcloud.co/v2/universal/apps/callRail/actions/summarize-call-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallRail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callRail/actions/summarize-call-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callRail/actions/summarize-call-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "account_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `account_id` | string | yes | The CallRail account ID. |
| `company_id` | string | no | Limit the summary to one company. |
| `group_by` | string | no | Group summary results by a supported dimension. |
| `fields` | string | no | Comma-separated summary fields to include. |
| `answer_status` | string | no | Filter by whether calls were answered or missed. |
| `first_time_callers` | boolean | no | Restrict results to first-time callers when true. |
| `lead_status` | string | no | Filter summary results by lead status. |
| `agent` | string | no | Limit the summary to calls attributed to a specific agent. |
| `date_range` | string | no | Standard CallRail date range filter. |
| `start_date` | string | no | Start of a custom date range in ISO 8601 format. |
| `end_date` | string | no | End of a custom date range in ISO 8601 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endDate": "string",
      "startDate": "string",
      "timeZone": "string",
      "totalResults": {
        "answeredCalls": 1,
        "totalCalls": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDate` | string |  |
| `startDate` | string |  |
| `timeZone` | string |  |
| `totalResults` | object |  |
| `totalResults.answeredCalls` | number |  |
| `totalResults.totalCalls` | number |  |

## Native endpoint

Through the native CallRail API, this operation is `GET /v3/a/:account_id/calls/summary.json` (base URL `https://api.callrail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/summarize-call-data.md) for the provider-specific parameters and requirements.

