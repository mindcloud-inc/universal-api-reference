# AMcards.com: Get Card Template Category

Retrieves a specific card template category from AMcards.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/get-card-template-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AMcards.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/get-card-template-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/get-card-template-category/run', {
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
| `categoryId` | number | no | AMcards category identifier from the `/category/` resource URI. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "parent": "string",
      "priority": 1,
      "resourceUri": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `parent` | string |  |
| `priority` | number |  |
| `resourceUri` | string |  |
| `title` | string |  |

## Native endpoint

Through the native AMcards.com API, this operation is `GET /category/:categoryId/` (base URL `https://amcards.com/.api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-card-template-category.md) for the provider-specific parameters and requirements.

