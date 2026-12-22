# Pilvio: Get Load Balancer



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-load-balancer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-load-balancer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "loadBalancerUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-load-balancer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "loadBalancerUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `loadBalancerUuid` | string | yes | UUID of the load balancer to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingAccountId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "networkUuid": "string",
      "userId": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAccountId` | number |  |
| `createdAt` | date |  |
| `networkUuid` | string |  |
| `userId` | number |  |
| `uuid` | string |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /network/load_balancers/{load_balancer_uuid}` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-load-balancer.md) for the provider-specific parameters and requirements.

