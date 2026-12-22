# KeyVox: Get Lock PIN Status

Retrieves a lock PIN status from KeyVox.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-lock-pin-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-lock-pin-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/get-lock-pin-status/run', {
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
      "pinCode": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pinCode` | string | スマートロックに配信される暗証番号です |
| `status` | string | "暗証番号の配信状況を返却します<br> 10:create in queue, 11:change in queue, 12:disable in queue,<br>20:creating,<br> 21:changing, 22:disabling,<br>30:created, 31:changed, 32:disabled,<br>90:create<br> error, 91:change error, 92:disable error" |

## Native endpoint

Through the native KeyVox API, this operation is `POST /v1/getLockPinStatus` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lock-pin-status.md) for the provider-specific parameters and requirements.

