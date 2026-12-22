# KeyVox: List Lock Events

Lists lock events in your KeyVox account.

```
POST https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-lock-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KeyVox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-lock-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-lock-events/run', {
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
      "list": [
        {
          "id": "string",
          "uid": "string",
          "uname": "Ava Chen",
          "uphone": "string"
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
| `list[].id` | string | ログID |
| `list[].uid` | string | ユーザーID |
| `list[].uname` | string | ユーザー名 |
| `list[].uphone` | string | ユーザー電話番号 |

## Native endpoint

Through the native KeyVox API, this operation is `POST /v1/locks/events` (base URL `https://eco.blockchainlock.io/api/eagle-pms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lock-events.md) for the provider-specific parameters and requirements.

