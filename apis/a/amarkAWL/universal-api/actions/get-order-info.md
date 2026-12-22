# Amark: Get Order Info



```
POST https://connect.mindcloud.co/v2/universal/apps/amarkAWL/actions/get-order-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amarkAWL/actions/get-order-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderNumber": "string",
    "orderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amarkAWL/actions/get-order-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderNumber": "string",
      "orderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderNumber` | string | yes | Required. Enter the Order Number that matches the Order ID. |
| `orderId` | number | yes | Required. Enter the numeric Order ID that matches the Order Number. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Amark API returns.

## Native endpoint

Through the native Amark API, this operation is `POST /Order/Info` (base URL `{{credentials.environment}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-info.md) for the provider-specific parameters and requirements.

