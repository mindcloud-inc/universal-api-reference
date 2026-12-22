# Shopkit: Get Store

Retrieves store details from Shopkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/get-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/get-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/get-store/run', {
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
      "currency": "string",
      "description": "string",
      "email": "ava@example.com",
      "enable_shipping_methods": true,
      "name": "Ava Chen",
      "navigation": {},
      "settings": {},
      "show_email": true,
      "url": "https://example.com",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `description` | string |  |
| `email` | string |  |
| `enable_shipping_methods` | boolean |  |
| `name` | string |  |
| `navigation` | object |  |
| `settings` | object |  |
| `show_email` | boolean |  |
| `url` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Shopkit API, this operation is `GET /store` (base URL `https://api.shopk.it/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-store.md) for the provider-specific parameters and requirements.

