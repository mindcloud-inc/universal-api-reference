# Pilvio: List Floating IPs



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-floating-ips/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-floating-ips/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "billingAccountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-floating-ips/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "billingAccountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billingAccountId` | string | yes | Billing account ID used to filter floating IPs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "billingAccountId": 1,
      "id": 1,
      "type": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `billingAccountId` | number |  |
| `id` | number |  |
| `type` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /network/ip_addresses` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-floating-ips.md) for the provider-specific parameters and requirements.

