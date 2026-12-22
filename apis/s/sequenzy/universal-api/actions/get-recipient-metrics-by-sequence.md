# Sequenzy: Get Recipient Metrics by Sequence

Retrieves recipient engagement metrics from Sequenzy for a sequence.

```
POST https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-recipient-metrics-by-sequence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sequenzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-recipient-metrics-by-sequence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-recipient-metrics-by-sequence/run', {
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
| `sequenceId` | string | no | Sequence ID to filter recipient metrics. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "limit": 1,
        "page": 1,
        "total": 1,
        "totalPages": 1
      },
      "recipients": {
        "clicked": [
          {}
        ],
        "email": "ava@example.com",
        "opened": {
          "at": "string",
          "campaignId": "string",
          "subject": "string"
        },
        "unsubscribed": true
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination.limit` | number |  |
| `pagination.page` | number |  |
| `pagination.total` | number |  |
| `pagination.totalPages` | number |  |
| `recipients` | array<object> |  |
| `recipients.clicked` | array<object> |  |
| `recipients.email` | string |  |
| `recipients.opened` | array<object> |  |
| `recipients.opened.at` | string |  |
| `recipients.opened.campaignId` | string |  |
| `recipients.opened.subject` | string |  |
| `recipients.unsubscribed` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native Sequenzy API, this operation is `GET /metrics/recipients` (base URL `https://api.sequenzy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recipient-metrics-by-sequence.md) for the provider-specific parameters and requirements.

