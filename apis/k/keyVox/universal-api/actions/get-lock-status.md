# KeyVox: Get Lock Status

Retrieves a lock status from KeyVox.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-lock-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-lock-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-lock-status/run', {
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
      "battery": "string",
      "pinType": "string",
      "relateBattery": "string",
      "relateType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `battery` | string | バッテリー残量 |
| `pinType` | string | 暗証番号方式を指定します。<br> 1:オンライン方式, 2:オフライン方式, 3:暗証番号非対応<br> ※この項目が存在しない場合、[3:暗証番号非対応]として処理してください |
| `relateBattery` | string | BCL-QR1と連動して利用しているロックのバッテリー残量です<br> ※BCL-QR1と連動するロックがある場合のみ項目が返却されます |
| `relateType` | string | BCL-QR1と連動して利用しているロックのタイプです<br> ※BCL-QR1と連動するロックがある場合のみ項目が返却されます |

## Native endpoint

Through the native KeyVox API, this operation is `POST /v1/getLockStatus` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lock-status.md) for the provider-specific parameters and requirements.

