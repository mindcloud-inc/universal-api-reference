# JVZoo: Cancel Recurring Payment

Cancels a recurring payment in JVZoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/cancel-recurring-payment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JVZoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/cancel-recurring-payment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "preKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jVZoo/actions/cancel-recurring-payment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "preKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `preKey` | string | yes | The key used for the recurring payment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canceled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canceled` | boolean | Whether the recurring payment was canceled. |

## Native endpoint

Through the native JVZoo API, this operation is `PUT /recurring_payment/:preKey` (base URL `https://api.jvzoo.com/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-recurring-payment.md) for the provider-specific parameters and requirements.

