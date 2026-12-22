# LimoExpress: List Currencies

Retrieves organization currencies from the LimoExpress platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LimoExpress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-currencies/run', {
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
      "active": 1,
      "code": "string",
      "id": "string",
      "name": "Ava Chen",
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number | Currency active flag. |
| `code` | string | Currency code. |
| `id` | string | Currency identifier. |
| `name` | string | Currency name. |
| `symbol` | string | Currency symbol. |

## Native endpoint

Through the native LimoExpress API, this operation is `GET /api/integration/currencies` (base URL `https://api.limoexpress.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-currencies.md) for the provider-specific parameters and requirements.

