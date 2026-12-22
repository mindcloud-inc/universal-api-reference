# SMMCode: Get Order Status



```
POST https://connect.mindcloud.co/v2/universal/apps/sMMCode/actions/get-order-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMMCode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMMCode/actions/get-order-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "order": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMMCode/actions/get-order-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "order": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `order` | string | yes | Order ID to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charge": "string",
      "currency": "string",
      "remains": "string",
      "start_count": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `charge` | string | Order charge. |
| `currency` | string | Charge currency. |
| `remains` | string | Remaining quantity. |
| `start_count` | string | Starting count for the order. |
| `status` | string | Order status. |

## Native endpoint

Through the native SMMCode API, this operation is `POST /api/v2` (base URL `https://extended.smmcode.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-status.md) for the provider-specific parameters and requirements.

