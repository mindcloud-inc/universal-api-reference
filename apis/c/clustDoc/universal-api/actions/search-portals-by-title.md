# ClustDoc: Search Portals By Title



```
POST https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-portals-by-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClustDoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-portals-by-title/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "test"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-portals-by-title/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "test"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Portal title to match. Default: `test`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "id": 1,
      "iframe_code": "string",
      "is_live": true,
      "owner_id": 1,
      "public_url": "https://example.com",
      "team_id": 1,
      "templates_ids": [
        1
      ],
      "title": "string",
      "updated_at": "string",
      "vanity_slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `id` | number |  |
| `iframe_code` | string |  |
| `is_live` | boolean |  |
| `owner_id` | number |  |
| `public_url` | string |  |
| `team_id` | number |  |
| `templates_ids` | array<number> |  |
| `title` | string |  |
| `updated_at` | string |  |
| `vanity_slug` | string |  |

## Native endpoint

Through the native ClustDoc API, this operation is `GET /portals` (base URL `https://api.clustdoc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-portals-by-title.md) for the provider-specific parameters and requirements.

