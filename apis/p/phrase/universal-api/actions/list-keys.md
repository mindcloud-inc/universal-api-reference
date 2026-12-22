# Phrase: List Keys

Retrieves translation keys for a project from Phrase.

```
POST https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phrase `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-keys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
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
| `branch` | string | no | Optional project branch name to scope key results. |
| `localeId` | string | no | Optional locale id used for translated or untranslated key filters. |
| `order` | string | no | Optional sort direction such as asc or desc. |
| `projectId` | string | yes | Phrase project id whose keys should be listed. |
| `q` | string | no | Optional Phrase search query for key names and supported qualifiers. |
| `sort` | string | no | Optional Phrase key sort field such as name, created_at, or updated_at. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "data_type": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "name_hash": "Ava Chen",
      "plural": true,
      "tags": [
        "string"
      ],
      "updated_at": "2026-05-07T12:00:00.000Z",
      "use_ordinal_rules": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `data_type` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `name_hash` | string |  |
| `plural` | boolean |  |
| `tags` | array<string> |  |
| `updated_at` | date |  |
| `use_ordinal_rules` | boolean |  |

## Native endpoint

Through the native Phrase API, this operation is `GET /projects/{project_id}/keys` (base URL `https://api.phrase.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-keys.md) for the provider-specific parameters and requirements.

