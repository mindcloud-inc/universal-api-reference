# Typeflo: List Authors

Retrieves author profiles from the Typeflo site.

```
POST https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-authors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeflo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-authors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-authors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `slug` | string | no | Filter authors by their unique slug. |
| `name` | string | no | Filter authors by name. |
| `email` | string | no | Filter authors by email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "email": "ava@example.com",
      "id": "string",
      "metadescription": "string",
      "name": "Ava Chen",
      "slug": "string",
      "socials": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string | Avatar URL for the author. |
| `createdAt` | date | When the author record was created. |
| `description` | string | Author bio or description. |
| `email` | string | The author email address. |
| `id` | string | The unique ID of the author. |
| `metadescription` | string | Meta description for the author. |
| `name` | string | The display name of the author. |
| `slug` | string | The unique slug of the author. |
| `socials` | object | Social profile metadata for the author when configured. |

## Native endpoint

Through the native Typeflo API, this operation is `GET /content/authors` (base URL `https://{{credentials.subdomain}}.typeflo.io/api/headless`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-authors.md) for the provider-specific parameters and requirements.

