# Notifyre SMS: List SMS Replies

Retrieves received SMS replies from Notifyre.

```
POST https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/list-sms-replies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notifyre SMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/list-sms-replies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/list-sms-replies/run', {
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
| `fromDate` | string | no | Inclusive start date filter for SMS replies. |
| `toDate` | string | no | Inclusive end date filter for SMS replies. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "smsReplies": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `smsReplies` | array<object> | Received SMS replies matching the requested filters. |
| `total` | number | Total matching SMS replies. |

## Native endpoint

Through the native Notifyre SMS API, this operation is `GET /sms/received` (base URL `https://api.notifyre.com/20220711`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sms-replies.md) for the provider-specific parameters and requirements.

