# Connecteam: List User Balances

Retrieve a list of user time-off balances within a policy type

```
POST https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-user-balances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Connecteam `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-user-balances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyTypeId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-user-balances/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyTypeId": "string"
    },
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
| `policyTypeId` | string | yes |  |
| `userIds` | array<number> | no | Accepts multiple values as an array. |
| `limit` | number | no | Default: `10`. |
| `offset` | number | no | Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "units": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `units` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Connecteam API, this operation is `GET /time-off/v1/policy-types/:policyTypeId/balances` (base URL `https://api.connecteam.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-balances.md) for the provider-specific parameters and requirements.

