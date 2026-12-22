# The Guardian: List Tags

Finds matching tags in The Guardian.

```
POST https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Guardian `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-tags/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-tags/run', {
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
| `q` | string | no | Return tags containing exactly this free text. |
| `reference` | string | no | Filter tags by reference value. |
| `referenceType` | string | no | Filter tags by reference type. |
| `section` | string | no | Filter tags to one or more sections. |
| `showReferences` | string | no | Comma-separated reference groups to include in each tag result. |
| `type` | string | no | Filter tags by type. |
| `webTitle` | string | no | Return tags whose web title starts with this prefix. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiUrl": "https://example.com",
      "bio": "string",
      "description": "string",
      "firstName": "Ava",
      "id": "string",
      "keywordType": "string",
      "lastName": "Chen",
      "sectionId": "string",
      "sectionName": "Ava Chen",
      "type": "string",
      "webTitle": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiUrl` | string |  |
| `bio` | string |  |
| `description` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `keywordType` | string |  |
| `lastName` | string |  |
| `sectionId` | string |  |
| `sectionName` | string |  |
| `type` | string |  |
| `webTitle` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native The Guardian API, this operation is `GET /tags` (base URL `https://content.guardianapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tags.md) for the provider-specific parameters and requirements.

