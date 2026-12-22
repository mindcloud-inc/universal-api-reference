# STEL Order: List Payment Options

Retrieves a list of payment options from STEL Order.

```
POST https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-payment-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STEL Order `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-payment-options/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-payment-options/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "default": true,
      "deleted": true,
      "description": "string",
      "id": 1,
      "linked-to-bank-account": true,
      "mxn-cfdi-key": "string",
      "name": "Ava Chen",
      "path": "string",
      "subject-to-sepa-payment": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default` | boolean |  |
| `deleted` | boolean |  |
| `description` | string |  |
| `id` | number |  |
| `linked-to-bank-account` | boolean |  |
| `mxn-cfdi-key` | string |  |
| `name` | string |  |
| `path` | string |  |
| `subject-to-sepa-payment` | boolean |  |

## Native endpoint

Through the native STEL Order API, this operation is `GET /paymentOptions` (base URL `https://app.stelorder.com/app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payment-options.md) for the provider-specific parameters and requirements.

