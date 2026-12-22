# Statsig: Get Ingestion Event Delta Ledger

Retrieves an ingestion event delta ledger from Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/get-ingestion-event-delta-ledger-get-console-v1-ingestion-events-delta/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/get-ingestion-event-delta-ledger-get-console-v1-ingestion-events-delta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/get-ingestion-event-delta-ledger-get-console-v1-ingestion-events-delta/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "string",
      "endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Expected valid date in the form of YYYY-MM-DD |
| `endDate` | string | yes | Expected valid date in the form of YYYY-MM-DD |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceName` | string | no |  |
| `eventName` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `GET /console/v1/ingestion/events/delta` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ingestion-event-delta-ledger-get-console-v1-ingestion-events-delta.md) for the provider-specific parameters and requirements.

