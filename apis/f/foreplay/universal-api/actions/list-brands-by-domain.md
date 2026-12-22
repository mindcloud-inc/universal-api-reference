# Foreplay: List Brands by Domain

Finds Foreplay brands by advertising domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/list-brands-by-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Foreplay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/list-brands-by-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/list-brands-by-domain/run', {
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
| `domain` | string | no | The domain to look up brands for. |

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

Through the native Foreplay API, this operation is `GET /api/brand/getBrandsByDomain` (base URL `https://public.api.foreplay.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-brands-by-domain.md) for the provider-specific parameters and requirements.

