# Bonusly: Approve Custom Reward Redemptions

Approves custom reward redemptions in Bonusly.

```
POST https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/approve-custom-reward-redemptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bonusly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/approve-custom-reward-redemptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idList": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/approve-custom-reward-redemptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idList": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idList` | string | yes | Custom reward redemption IDs to approve. |
| `state` | string | no | Optional approval state value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvedAt": "string",
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvedAt` | string |  |
| `id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Bonusly API, this operation is `POST /custom_rewards_redemptions/approve` (base URL `https://bonus.ly/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/approve-custom-reward-redemptions.md) for the provider-specific parameters and requirements.

