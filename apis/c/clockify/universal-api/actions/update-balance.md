# Clockify: Update Balance

Updates a time off balance in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/update-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/update-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "policyId": "string",
    "userIds[]": [
      "string"
    ],
    "value": "100"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/update-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "policyId": "string",
      "userIds[]": ["string"],
      "value": "100"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |
| `policyId` | string<string> | yes |  |
| `userIds[]` | array<string> | yes |  |
| `value` | number | yes | Example: `100`. |
| `note` | string | no | Example: `Sample note`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balances": [
        [
          {}
        ]
      ],
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balances[]` | array<object> |  |
| `balances[].balance` | number |  |
| `balances[].id` | string |  |
| `balances[].negativeBalanceAmount` | number |  |
| `balances[].negativeBalanceLimit` | boolean |  |
| `balances[].policyArchived` | boolean |  |
| `balances[].policyId` | string |  |
| `balances[].policyName` | string |  |
| `balances[].policyTimeUnit` | string |  |
| `balances[].total` | number |  |
| `balances[].used` | number |  |
| `balances[].userId` | string |  |
| `balances[].userName` | string |  |
| `balances[].workspaceId` | string |  |
| `count` | number |  |

## Native endpoint

Through the native Clockify API, this operation is `PATCH workspaces/:workspaceId/time-off/balance/policy/:policyId` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-balance.md) for the provider-specific parameters and requirements.

