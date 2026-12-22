# Uwear.ai: Get Clothing Item Details

Retrieves clothing item details from Uwear.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-clothing-item-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uwear.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-clothing-item-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-clothing-item-details/run', {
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
| `clothing_item_id` | string | no | The clothing item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clothing_item_back_url": "https://example.com",
      "clothing_item_id": 1,
      "clothing_item_name": "Ava Chen",
      "clothing_item_url": "https://example.com",
      "created_at": "string",
      "description": "string",
      "description_back": "string",
      "external_clothing_item_back_url": "https://example.com",
      "external_clothing_item_url": "https://example.com",
      "gender": "string",
      "product_page_url": "https://example.com",
      "season_color": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clothing_item_back_url` | string |  |
| `clothing_item_id` | number |  |
| `clothing_item_name` | string |  |
| `clothing_item_url` | string |  |
| `created_at` | string |  |
| `description` | string |  |
| `description_back` | string |  |
| `external_clothing_item_back_url` | string |  |
| `external_clothing_item_url` | string |  |
| `gender` | string |  |
| `product_page_url` | string |  |
| `season_color` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Uwear.ai API, this operation is `GET /api/v1/clothing-item/:clothing_item_id` (base URL `https://api.uwear.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-clothing-item-details.md) for the provider-specific parameters and requirements.

