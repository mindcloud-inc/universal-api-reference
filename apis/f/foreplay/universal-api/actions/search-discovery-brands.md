# Foreplay: Search Discovery Brands

Finds brands in Foreplay's discovery index.

```
POST https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/search-discovery-brands/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Foreplay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/search-discovery-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/search-discovery-brands/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The brand search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ad_library_id": "string",
      "avatar": "string",
      "category": "string",
      "description": {
        "text": "string"
      },
      "id": "string",
      "is_delegate_page_with_linked_primary_profile": true,
      "name": "Ava Chen",
      "url": "https://example.com",
      "verification_status": "string",
      "websites": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ad_library_id` | string |  |
| `avatar` | string |  |
| `category` | string |  |
| `description.text` | string |  |
| `id` | string |  |
| `is_delegate_page_with_linked_primary_profile` | boolean |  |
| `name` | string |  |
| `url` | string |  |
| `verification_status` | string |  |
| `websites[]` | string |  |

## Native endpoint

Through the native Foreplay API, this operation is `GET /api/discovery/brands` (base URL `https://public.api.foreplay.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-discovery-brands.md) for the provider-specific parameters and requirements.

