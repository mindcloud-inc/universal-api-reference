# Bridge: List Payment Requests

Retrieves payment requests from Bridge.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-payment-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-payment-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-payment-requests/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | string | no | Cursor pointing to the start of the desired set |
| `since` | date | no | Limit to payment requests created after the specified date. Format example: 2024-09-21T22:00:00.000Z |
| `until` | date | no | Limit to payment payment requests created before the specified date. Format example: 2024-09-21T22:00:00.000Z |
| `status` | string | no | You can filter payment payment requests by status |
| `paymentLinkId` | string | no | You can filter payment requests linked to a payment link by setting a payment link id here |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridge API returns.

## Native endpoint

Through the native Bridge API, this operation is `GET /payment/payment-requests` (base URL `https://api.bridgeapi.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-requests.md) for the provider-specific parameters and requirements.

