# KeyVox: List Plans

Lists room plans in your KeyVox account.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-plans/run', {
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
| `count` | string | no | １ページ件数 |
| `page` | string | no | ページ番号 |
| `placeId` | string | no | 場所ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "list": [
        {
          "commodityId": "string",
          "commodityName": "Ava Chen",
          "orgId": "string",
          "placeId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `list[].commodityId` | string | 部屋プランID |
| `list[].commodityName` | string | 部屋プラン名 |
| `list[].orgId` | string | 組織ID |
| `list[].placeId` | string | 場所ID |

## Native endpoint

Through the native KeyVox API, this operation is `POST /plan/list` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-plans.md) for the provider-specific parameters and requirements.

