# Control D: List Services In Category

Retrieves services in a category from Control D.

```
POST https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-services-in-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Control D `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-services-in-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-services-in-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | yes | Category name |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "locations": [
        "string"
      ],
      "name": "Ava Chen",
      "PK": "string",
      "unlock_location": "string",
      "warning": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `locations` | array<string> |  |
| `name` | string |  |
| `PK` | string |  |
| `unlock_location` | string |  |
| `warning` | string |  |

## Native endpoint

Through the native Control D API, this operation is `GET /services/categories/:category` (base URL `https://api.controld.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-services-in-category.md) for the provider-specific parameters and requirements.

