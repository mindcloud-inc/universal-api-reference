# vPlan: Create Item

Creates a new item in vPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/create-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a vPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/create-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/create-item/run', {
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
      "code": "string",
      "created_at": "string",
      "description": "string",
      "external_ref": "string",
      "id": "string",
      "location": "string",
      "note": "string",
      "stockmanagement": true,
      "type": "string",
      "unit": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Item code. |
| `created_at` | string | Creation timestamp. |
| `description` | string | Item description. |
| `external_ref` | string | External reference. |
| `id` | string | Item identifier. |
| `location` | string | Item location. |
| `note` | string | Item note. |
| `stockmanagement` | boolean | Whether stock management is enabled. |
| `type` | string | Item type. |
| `unit` | string | Item unit. |
| `updated_at` | string | Last update timestamp. |

## Native endpoint

Through the native vPlan API, this operation is `POST /item` (base URL `https://api.vplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-item.md) for the provider-specific parameters and requirements.

