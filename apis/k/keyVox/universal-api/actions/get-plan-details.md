# KeyVox: Get Plan Details

Retrieves room plan details from KeyVox.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-plan-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-plan-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-plan-details/run', {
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
| `commodityId` | string | no | 部屋プランID |
| `placeId` | string | no | 場所ID |
| `targetType` | string | no | プランタイプ<br>"order":予約<br>"order"で指定された場合、「貸出不可時間」を返却する |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commodityId": "string",
      "commodityName": "Ava Chen",
      "orgId": "string",
      "placeId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commodityId` | string | 部屋プランID |
| `commodityName` | string | 部屋プラン名 |
| `orgId` | string | 組織ID |
| `placeId` | string | 場所ID |

## Native endpoint

Through the native KeyVox API, this operation is `POST /plan/detail` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-plan-details.md) for the provider-specific parameters and requirements.

