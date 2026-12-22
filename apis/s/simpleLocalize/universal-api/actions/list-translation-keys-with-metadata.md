# SimpleLocalize: List Translation Keys With Metadata

Retrieves translation keys with metadata from SimpleLocalize.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/list-translation-keys-with-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleLocalize `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/list-translation-keys-with-metadata/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/list-translation-keys-with-metadata/run', {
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
| `key` | string | no |  |
| `namespace` | string | no |  |
| `sort` | list | no | One of: `created_at`, `deprecated_at`, `last_seen_at`, `modified_at`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charactersLimit": 1,
      "codeDescription": "string",
      "createdAt": "string",
      "createdSource": "string",
      "description": "string",
      "key": "string",
      "lastSeenAt": "string",
      "lastSeenSource": "string",
      "namespace": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `charactersLimit` | number |  |
| `codeDescription` | string |  |
| `createdAt` | string |  |
| `createdSource` | string |  |
| `description` | string |  |
| `key` | string |  |
| `lastSeenAt` | string |  |
| `lastSeenSource` | string |  |
| `namespace` | string |  |

## Native endpoint

Through the native SimpleLocalize API, this operation is `GET /api/v1/translation-keys` (base URL `https://api.simplelocalize.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-translation-keys-with-metadata.md) for the provider-specific parameters and requirements.

