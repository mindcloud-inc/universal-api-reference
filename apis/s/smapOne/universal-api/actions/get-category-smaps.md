# smapOne: Get category smaps

Retrieves smaps in a category from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-category-smaps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-category-smaps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-category-smaps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category_id` | string | yes | The category id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "smapId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `smapId` | string |  |
| `title` | string |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /smaps/overview/categories/{categoryId}` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-category-smaps.md) for the provider-specific parameters and requirements.

