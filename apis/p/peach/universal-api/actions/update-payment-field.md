# Peach: Update Payment Field

Updates a payment field in Peach.

```
POST https://connect.mindcloud.co/v2/universal/apps/peach/actions/update-payment-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Peach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peach/actions/update-payment-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentId": "string",
    "key": "string",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peach/actions/update-payment-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentId": "string",
      "key": "string",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentId` | string | yes | The payment ID to update. |
| `key` | string | yes | The payment field key to update, for example donorFirstName. |
| `value` | string | yes | The new value for the selected field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Peach API, this operation is `PUT /payment/:paymentId` (base URL `https://api.peach-in.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-payment-field.md) for the provider-specific parameters and requirements.

