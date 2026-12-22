# Fourthwall: Get Current Shop

Retrieves the current shop from Fourthwall.

```
POST https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-current-shop/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fourthwall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-current-shop/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-current-shop/run', {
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
      "domain": "string",
      "id": "string",
      "name": "Ava Chen",
      "publicDomain": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `id` | string |  |
| `name` | string |  |
| `publicDomain` | string |  |

## Native endpoint

Through the native Fourthwall API, this operation is `GET /open-api/v1.0/shops/current` (base URL `https://api.fourthwall.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-shop.md) for the provider-specific parameters and requirements.

