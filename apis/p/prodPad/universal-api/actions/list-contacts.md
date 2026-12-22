# ProdPad: List Contacts

Retrieves contacts from ProdPad.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProdPad `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-contacts/run', {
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
| `company` | string | no |  |
| `persona` | string | no |  |
| `jobRole` | string | no |  |
| `tags` | string | no | Accepts multiple values in one string, delimited by `,`. |
| `name` | string | no |  |
| `externalId` | string | no |  |
| `externalUrl` | string | no |  |
| `email` | string | no |  |
| `feedbacks` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact_count": 1,
      "contacts": [
        {
          "about": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "email": "ava@example.com",
          "id": "string",
          "name": "Ava Chen",
          "phone": "string",
          "updated_at": "2026-05-07T12:00:00.000Z"
        }
      ],
      "include": {
        "deleted": true,
        "feedbacks": true,
        "numeric_id": true
      },
      "page": 1,
      "size": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact_count` | number |  |
| `contacts[].about` | string |  |
| `contacts[].created_at` | date |  |
| `contacts[].email` | string |  |
| `contacts[].id` | string |  |
| `contacts[].name` | string |  |
| `contacts[].phone` | string |  |
| `contacts[].updated_at` | date |  |
| `include.deleted` | boolean |  |
| `include.feedbacks` | boolean |  |
| `include.numeric_id` | boolean |  |
| `page` | number |  |
| `size` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native ProdPad API, this operation is `GET /contacts` (base URL `https://api.prodpad.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

