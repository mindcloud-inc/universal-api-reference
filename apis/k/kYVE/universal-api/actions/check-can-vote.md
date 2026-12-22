# KYVE: Check Can Vote



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/check-can-vote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/check-can-vote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "poolId": "string",
    "staker": "string",
    "voter": "string",
    "storageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/check-can-vote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "poolId": "string",
      "staker": "string",
      "voter": "string",
      "storageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `poolId` | string | yes | Pool ID to check voting against. |
| `staker` | string | yes | Staker address. |
| `voter` | string | yes | Voter address. |
| `storageId` | string | yes | Storage ID of the bundle. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "possible": true,
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `possible` | boolean |  |
| `reason` | string |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/query/v1beta1/can_vote/{pool_id}/{staker}/{voter}/{storage_id}` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-can-vote.md) for the provider-specific parameters and requirements.

