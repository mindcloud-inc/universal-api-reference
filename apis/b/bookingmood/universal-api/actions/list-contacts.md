# Bookingmood: List Contacts

Retrieves contact records from the Bookingmood API.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookingmood `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/list-contacts/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "avatar": "string",
      "city": "string",
      "company_name": "Ava Chen",
      "country": "string",
      "country_code": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "creator_id": "string",
      "e_invoice_address": "string",
      "e_invoice_scheme": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "language": "string",
      "last_name": "Chen",
      "meta": [
        {}
      ],
      "name": "Ava Chen",
      "notes": "string",
      "organization_id": "string",
      "phone": "string",
      "province": "string",
      "state": "string",
      "street": "string",
      "street2": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `avatar` | string |  |
| `city` | string |  |
| `company_name` | string |  |
| `country` | string |  |
| `country_code` | string |  |
| `created_at` | date |  |
| `creator_id` | string |  |
| `e_invoice_address` | string |  |
| `e_invoice_scheme` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `language` | string |  |
| `last_name` | string |  |
| `meta` | array<object> |  |
| `name` | string |  |
| `notes` | string |  |
| `organization_id` | string |  |
| `phone` | string |  |
| `province` | string |  |
| `state` | string |  |
| `street` | string |  |
| `street2` | string |  |
| `updated_at` | date |  |
| `zip` | string |  |

## Native endpoint

Through the native Bookingmood API, this operation is `GET /contacts` (base URL `https://api.bookingmood.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

