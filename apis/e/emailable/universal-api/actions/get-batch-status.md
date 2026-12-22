# Emailable: Get Batch Status

Retrieves the status of a batch from Emailable.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailable/actions/get-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emailable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailable/actions/get-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "5cf6dd30093f96d2ac34bb0a"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailable/actions/get-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "5cf6dd30093f96d2ac34bb0a"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes | The batch ID returned when you created the verification batch. Example: `5cf6dd30093f96d2ac34bb0a`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `partial` | boolean | no | Set to true to include partial results while a batch of up to 1,000 emails is still verifying. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emails": [
        {
          "email": "ava@example.com",
          "score": 1,
          "state": "ava@example.com"
        }
      ],
      "id": "string",
      "message": "string",
      "reasonCounts": {
        "acceptedEmail": 1,
        "invalidDomain": 1,
        "invalidEmail": 1,
        "invalidSmtp": 1,
        "lowDeliverability": 1,
        "lowQuality": 1,
        "noConnect": 1,
        "rejectedEmail": 1,
        "timeout": 1,
        "unavailableSmtp": 1,
        "unexpectedError": 1
      },
      "totalCounts": {
        "deliverable": 1,
        "duplicate": 1,
        "processed": 1,
        "risky": 1,
        "total": 1,
        "undeliverable": 1,
        "unknown": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emails[].email` | string |  |
| `emails[].score` | number |  |
| `emails[].state` | string |  |
| `id` | string |  |
| `message` | string |  |
| `reasonCounts.acceptedEmail` | number |  |
| `reasonCounts.invalidDomain` | number |  |
| `reasonCounts.invalidEmail` | number |  |
| `reasonCounts.invalidSmtp` | number |  |
| `reasonCounts.lowDeliverability` | number |  |
| `reasonCounts.lowQuality` | number |  |
| `reasonCounts.noConnect` | number |  |
| `reasonCounts.rejectedEmail` | number |  |
| `reasonCounts.timeout` | number |  |
| `reasonCounts.unavailableSmtp` | number |  |
| `reasonCounts.unexpectedError` | number |  |
| `totalCounts.deliverable` | number |  |
| `totalCounts.duplicate` | number |  |
| `totalCounts.processed` | number |  |
| `totalCounts.risky` | number |  |
| `totalCounts.total` | number |  |
| `totalCounts.undeliverable` | number |  |
| `totalCounts.unknown` | number |  |

## Native endpoint

Through the native Emailable API, this operation is `GET /v1/batch` (base URL `https://api.emailable.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-status.md) for the provider-specific parameters and requirements.

