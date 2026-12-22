# Habitica: Get Inventory Buy List

Retrieves items available for purchase in Habitica.

```
POST https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-inventory-buy-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Habitica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-inventory-buy-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-inventory-buy-list/run', {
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
      "key": "string",
      "klass": "string",
      "notes": "string",
      "set": "string",
      "text": "string",
      "type": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `key` | string |  |
| `klass` | string |  |
| `notes` | string |  |
| `set` | string |  |
| `text` | string |  |
| `type` | string |  |
| `value` | number |  |

## Native endpoint

Through the native Habitica API, this operation is `GET /user/inventory/buy` (base URL `https://habitica.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory-buy-list.md) for the provider-specific parameters and requirements.

