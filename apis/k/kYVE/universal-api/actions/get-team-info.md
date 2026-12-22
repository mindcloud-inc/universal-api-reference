# KYVE: Get Team Info



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-team-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-team-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-team-info/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "available_account_rewards": "string",
      "available_authority_rewards": "string",
      "available_team_allocation": "string",
      "bcp_authority": "string",
      "claimed_account_rewards": "string",
      "claimed_authority_rewards": "string",
      "foundation_authority": "string",
      "issued_team_allocation": "string",
      "required_module_balance": "string",
      "team_module_balance": "string",
      "total_account_rewards": "string",
      "total_authority_rewards": "string",
      "total_team_allocation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available_account_rewards` | string |  |
| `available_authority_rewards` | string |  |
| `available_team_allocation` | string |  |
| `bcp_authority` | string |  |
| `claimed_account_rewards` | string |  |
| `claimed_authority_rewards` | string |  |
| `foundation_authority` | string |  |
| `issued_team_allocation` | string |  |
| `required_module_balance` | string |  |
| `team_module_balance` | string |  |
| `total_account_rewards` | string |  |
| `total_authority_rewards` | string |  |
| `total_team_allocation` | string |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/team/v1beta1/team_info` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-info.md) for the provider-specific parameters and requirements.

