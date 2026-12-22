# KeyVox: List Booking Orders

Lists booking orders in your KeyVox account.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-booking-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-booking-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-booking-orders/run', {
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
| `unitId` | string | no | WEB管理画面「BACS」で設定したドア(部屋)ごとに割り当てられるユニークIDです。getUnitsで取得可能です |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkIn": "string",
      "checkOut": "string",
      "orderId": "string",
      "pinCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkIn` | string | チェックイン予定日時、1970/01/01からの秒数(UNIX時間)で指定します |
| `checkOut` | string | チェックアウト予定日時、1970/01/01からの秒数(UNIX時間)で指定します |
| `orderId` | string | 予約番号 |
| `pinCode` | string | スマートロックに配信される6桁の暗証番号です |

## Native endpoint

Through the native KeyVox API, this operation is `POST /v1/getBookingOrders` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-orders.md) for the provider-specific parameters and requirements.

