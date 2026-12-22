# KeyVox: List Lockers

Lists lockers in your KeyVox account.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-lockers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-lockers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-lockers/run', {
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
      "deviceId": "string",
      "deviceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deviceId` | string | スマートロッカーを識別するユニークIDです |
| `deviceName` | string | WEB管理画面「BACS」で設定したスマートロッカーの名称です |

## Native endpoint

Through the native KeyVox API, this operation is `POST /v1/getLockers` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lockers.md) for the provider-specific parameters and requirements.

