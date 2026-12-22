# Edoobox: List Categories

Retrieves a list of categories from Edoobox.

```
POST https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edoobox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/list-categories/run', {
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
      "archive": true,
      "category": "string",
      "design": "string",
      "id": "string",
      "image": true,
      "internalCode": "string",
      "name": "Ava Chen",
      "order": 1,
      "preventMultipleBookings": true,
      "rowLft": 1,
      "rowRgt": 1,
      "trash": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archive` | boolean |  |
| `category` | string |  |
| `design` | string |  |
| `id` | string |  |
| `image` | boolean |  |
| `internalCode` | string |  |
| `name` | string |  |
| `order` | number |  |
| `preventMultipleBookings` | boolean |  |
| `rowLft` | number |  |
| `rowRgt` | number |  |
| `trash` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Edoobox API, this operation is `GET /category/list` (base URL `https://app2.edoobox.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

