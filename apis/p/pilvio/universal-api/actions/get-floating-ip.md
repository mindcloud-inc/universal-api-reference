# Pilvio: Get Floating IP



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-floating-ip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-floating-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicIpv4Address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-floating-ip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicIpv4Address": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicIpv4Address` | string | yes | Public IPv4 address to retrieve. |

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

Through the native Pilvio API, this operation is `GET /network/ip_addresses/{public_ipv4_address}` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-floating-ip.md) for the provider-specific parameters and requirements.

