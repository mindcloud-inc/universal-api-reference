# SMSEdge: Get Sending Reports

Retrieves SMS sending reports from SMSEdge.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSEdge/actions/get-sending-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSEdge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSEdge/actions/get-sending-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSEdge/actions/get-sending-reports/run', {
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
| `date_from` | string | no | Filter results by minimum date in YYYY-MM-DD format. |
| `date_to` | string | no | Filter results by maximum date in YYYY-MM-DD format. |
| `limit` | number | no | Maximum items to return per request. |
| `offset` | number | no | Number of items to skip before returning results. |
| `status` | string | no | Filter by SMS sending status: sent, waiting, failed. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMSEdge API returns.

## Native endpoint

Through the native SMSEdge API, this operation is `GET /reports/sending/` (base URL `https://api.smsedge.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sending-reports.md) for the provider-specific parameters and requirements.

