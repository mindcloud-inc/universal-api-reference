# KYVE: Get Tokenize Share Record Rewards



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-tokenize-share-record-rewards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-tokenize-share-record-rewards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ownerAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-tokenize-share-record-rewards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ownerAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ownerAddress` | string | yes | Owner address to query tokenize share record rewards for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rewards": [
        {}
      ],
      "total": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rewards` | array<object> |  |
| `total` | array<object> |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/liquid/v1beta1/{owner_address}/tokenize_share_record_rewards` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tokenize-share-record-rewards.md) for the provider-specific parameters and requirements.

