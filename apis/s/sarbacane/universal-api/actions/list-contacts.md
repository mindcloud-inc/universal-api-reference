# Sarbacane: List Contacts

Retrieves contacts from a Sarbacane list.

```
POST https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sarbacane `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-contacts/run', {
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
| `email` | string | no | Filter contacts by exact email address. |
| `end` | string | no | Filter contacts modified on or before this ISO timestamp. |
| `listId` | string | no | Sarbacane list ID. |
| `phone` | string | no | Filter contacts by exact phone number. |
| `search` | string | no | Search text across contact fields. |
| `start` | string | no | Filter contacts modified on or after this ISO timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "edited": "string",
      "email": "ava@example.com",
      "id": "string",
      "phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string | Contact creation timestamp. |
| `edited` | string | Last modification timestamp. |
| `email` | string | Primary email address. |
| `id` | string | Sarbacane contact ID. |
| `phone` | string | Primary phone number. |

## Native endpoint

Through the native Sarbacane API, this operation is `GET /lists/{listId}/contacts` (base URL `https://api.sarbacane.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

