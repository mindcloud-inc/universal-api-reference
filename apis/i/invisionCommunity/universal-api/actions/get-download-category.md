# Invision Community: Get Download Category



```
POST https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-download-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invision Community `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-download-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-download-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Category identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "class": "string",
      "club": 1,
      "id": 1,
      "name": "Ava Chen",
      "parentId": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `class` | string |  |
| `club` | number |  |
| `id` | number |  |
| `name` | string |  |
| `parentId` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Invision Community API, this operation is `GET /downloads/categories/:id` (base URL `{{credentials.communityBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-download-category.md) for the provider-specific parameters and requirements.

