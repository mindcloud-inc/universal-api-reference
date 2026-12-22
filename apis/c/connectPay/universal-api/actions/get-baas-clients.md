# ConnectPay: Get BaaS Clients

Retrieves BaaS clients from ConnectPay.

```
POST https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-baas-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConnectPay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-baas-clients/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-baas-clients/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `baasClientId` | string | no | Optional BaaS client ID filter. |
| `baasClientStatus` | string | no | Optional BaaS client status filter. |
| `customerName` | string | no | Optional BaaS customer name fragment filter. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ConnectPay API returns.

## Native endpoint

Through the native ConnectPay API, this operation is `GET /ob/baas/clients` (base URL `https://api-stage.connectpay.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-baas-clients.md) for the provider-specific parameters and requirements.

