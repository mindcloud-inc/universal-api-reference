# Marketing Master IO: List Contacts

Retrieves contacts from Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-contacts/run', {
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
| `book_id` | string | no | Filter contacts by contact book ID. |
| `tag` | string | no | Filter contacts by tag ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "book_id": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "last_name": "Chen",
      "phone_number": "string",
      "subscriber": true,
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `book_id` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `last_name` | string |  |
| `phone_number` | string |  |
| `subscriber` | boolean |  |
| `tag` | string |  |

## Native endpoint

Through the native Marketing Master IO API, this operation is `GET /v1/contacts/list` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

