# Phrase: List Locales

Retrieves locales for a project from Phrase.

```
POST https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-locales/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phrase `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-locales/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-locales/run', {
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
| `branch` | string | no | Optional project branch name to scope locale results. |
| `projectId` | string | yes | Phrase project id whose locales should be listed. |
| `sortBy` | string | no | Optional Phrase locale sort order such as name_asc or default_desc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "default": true,
      "fallback_locale": {},
      "id": "string",
      "main": true,
      "name": "Ava Chen",
      "ordinal_plural_forms": [
        "string"
      ],
      "plural_forms": [
        "string"
      ],
      "rtl": true,
      "source_locale": {},
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `created_at` | date |  |
| `default` | boolean |  |
| `fallback_locale` | object |  |
| `id` | string |  |
| `main` | boolean |  |
| `name` | string |  |
| `ordinal_plural_forms` | array<string> |  |
| `plural_forms` | array<string> |  |
| `rtl` | boolean |  |
| `source_locale` | object |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Phrase API, this operation is `GET /projects/{project_id}/locales` (base URL `https://api.phrase.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-locales.md) for the provider-specific parameters and requirements.

