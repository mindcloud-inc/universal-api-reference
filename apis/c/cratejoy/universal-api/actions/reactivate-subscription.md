# Cratejoy: Reactivate Subscription

Reactivates a subscription in Cratejoy.

```
POST https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/reactivate-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cratejoy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/reactivate-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/reactivate-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionId` | number | yes | The Cratejoy subscription ID. |
| `logNote` | string | no | A note recorded when reactivating the subscription. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autorenew": true,
      "credit": 1,
      "end_date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "note": "string",
      "product_billing_id": 1,
      "skipped_date": "2026-05-07T12:00:00.000Z",
      "start_date": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autorenew` | boolean |  |
| `credit` | number |  |
| `end_date` | date |  |
| `id` | number |  |
| `note` | string |  |
| `product_billing_id` | number |  |
| `skipped_date` | date |  |
| `start_date` | date |  |
| `status` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Cratejoy API, this operation is `PUT /v1/subscriptions/:subscriptionId/reactivate/` (base URL `https://api.cratejoy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reactivate-subscription.md) for the provider-specific parameters and requirements.

