# openpm: Search Packages



```
POST https://connect.mindcloud.co/v2/universal/apps/openpm/actions/search-packages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a openpm `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openpm/actions/search-packages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openpm/actions/search-packages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact_email": "ava@example.com",
      "created_at": "2026-05-07T12:00:00.000Z",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domain": "string",
      "id": "string",
      "legal_info_url": "https://example.com",
      "logo_url": "https://example.com",
      "machine_description": "string",
      "machine_name": "Ava Chen",
      "name": "Ava Chen",
      "published_at": "2026-05-07T12:00:00.000Z",
      "total_count": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact_email` | string | Package contact email. |
| `created_at` | date | Package creation date. |
| `deleted_at` | date | Runtime deletion timestamp when present. |
| `description` | string | Package description. |
| `domain` | string | Package domain. |
| `id` | string | Package id. |
| `legal_info_url` | string | Package legal information URL. |
| `logo_url` | string | Package logo URL. |
| `machine_description` | string | Package description for machines. |
| `machine_name` | string | Package name for machines. |
| `name` | string | Package name. |
| `published_at` | date | Package publication date. |
| `total_count` | string | Runtime total count value included by package list responses. |
| `updated_at` | date | Package last update date. |
| `user_id` | string | Package owner user id. |
| `version` | string | Package version. |

## Native endpoint

Through the native openpm API, this operation is `GET /packages/search` (base URL `https://openpm.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-packages.md) for the provider-specific parameters and requirements.

