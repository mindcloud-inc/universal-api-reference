# GoAffPro: List Rewards

Retrieves a list of affiliate rewards from GoAffPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-rewards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoAffPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-rewards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-rewards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `affiliateId` | string | no | Only return rewards for this affiliate ID. |
| `fields[]` | array<string> | yes | Fields to include in returned rewards. |
| `status` | string | no | Only return rewards with this status. |
| `type` | string | no | Only return rewards with this type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliateId": 1,
      "amount": 1,
      "created": "string",
      "id": 1,
      "level": 1,
      "metadata": "string",
      "orderId": 1,
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateId` | number |  |
| `amount` | number |  |
| `created` | string |  |
| `id` | number |  |
| `level` | number |  |
| `metadata` | string |  |
| `orderId` | number |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native GoAffPro API, this operation is `GET /admin/rewards` (base URL `https://api.goaffpro.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rewards.md) for the provider-specific parameters and requirements.

