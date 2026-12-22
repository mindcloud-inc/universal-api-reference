# Botbaba: List Product Categories



```
POST https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/list-product-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botbaba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/list-product-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/list-product-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | number | yes | The Botbaba bot identifier. |
| `searchKey` | string | no | Optional search text for category names. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": 1,
      "botName": "Ava Chen",
      "categoryName": "Ava Chen",
      "description": "string",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | number |  |
| `botName` | string |  |
| `categoryName` | string |  |
| `description` | string |  |
| `id` | number |  |

## Native endpoint

Through the native Botbaba API, this operation is `GET /api/GetProductCategories` (base URL `https://app.botbaba.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-product-categories.md) for the provider-specific parameters and requirements.

