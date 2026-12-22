# MailerSend: Get Analytics By Date



```
POST https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-analytics-by-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-analytics-by-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateFrom": "string",
    "dateTo": "string",
    "event": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-analytics-by-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateFrom": "string",
      "dateTo": "string",
      "event": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | string | yes | Start datetime for analytics results in YYYY-MM-DD HH:mm:ss format. |
| `dateTo` | string | yes | End datetime for analytics results in YYYY-MM-DD HH:mm:ss format. |
| `event` | string | yes | Analytics event types to include. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateFrom": "string",
      "dateTo": "string",
      "groupBy": "string",
      "stats": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateFrom` | string | Analytics date range start returned by MailerSend. |
| `dateTo` | string | Analytics date range end returned by MailerSend. |
| `groupBy` | string | Aggregation grouping used for the analytics response. |
| `stats` | array<object> | Per-period analytics stats rows returned by MailerSend. |

## Native endpoint

Through the native MailerSend API, this operation is `GET /analytics/date` (base URL `https://api.mailersend.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analytics-by-date.md) for the provider-specific parameters and requirements.

