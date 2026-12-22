# Flow App: Get Event Summary CSV



```
POST https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/get-event-summary-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/get-event-summary-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/get-event-summary-csv/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionToken` | string | yes | The event session token for the compiled summary CSV report. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendeeChat": "string",
      "operatorChat": "string",
      "registrants": "string",
      "surveyResults": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendeeChat` | string | CSV data for attendee chat, matching the attendee chat CSV report. |
| `operatorChat` | string | CSV data for operator chat, matching the operator chat CSV report. |
| `registrants` | string | CSV data for registrants, matching the registrants CSV report. |
| `surveyResults` | string | Survey report data returned in Flow's compiled summary payload. |

## Native endpoint

Through the native Flow App API, this operation is `GET /reports/events/sessions/csv/summary/:sessionToken` (base URL `https://prod.flowapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-summary-csv.md) for the provider-specific parameters and requirements.

