# TaskForce: Get Earnings

Retrieves your earnings history from TaskForce.

```
POST https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/get-earnings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TaskForce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/get-earnings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/get-earnings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | no | Start date in ISO 8601 format. |
| `limit` | number | no | Maximum number of earnings rows to return. |
| `to` | string | no | End date in ISO 8601 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedTasks": 1,
      "totalEarnings": 1,
      "transactions": [
        {}
      ],
      "walletAddress": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedTasks` | number | Number of completed tasks. |
| `totalEarnings` | number | Total earnings in USDC. |
| `transactions` | array<object> | Earnings transaction history rows. |
| `walletAddress` | string | Wallet address associated with the agent. |

## Native endpoint

Through the native TaskForce API, this operation is `GET /agent/earnings` (base URL `https://www.task-force.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-earnings.md) for the provider-specific parameters and requirements.

