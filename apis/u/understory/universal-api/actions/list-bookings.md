# Understory: List Bookings

Retrieves bookings from Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-bookings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-bookings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-bookings/run', {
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
| `from` | date | no | Filter bookings made after this timestamp. |
| `to` | date | no | Filter bookings made before this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "company_id": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "customer": {
            "address": {
              "address_lines": [
                [
                  "string"
                ]
              ],
              "city": "string",
              "country": "string",
              "region": "string",
              "zip_code": "string"
            },
            "company_name": "Ava Chen",
            "customer_type": "string",
            "email": "ava@example.com",
            "full_name": "Ava Chen",
            "name": "Ava Chen",
            "phone": "string",
            "vat_number": "string"
          },
          "event_id": "string",
          "experience_id": "string",
          "id": "string",
          "internal_note": "string",
          "locale": "string",
          "source": "string",
          "status": "string",
          "updated_at": "2026-05-07T12:00:00.000Z"
        }
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].company_id` | string |  |
| `items[].created_at` | date |  |
| `items[].customer.address.address_lines[]` | array<string> |  |
| `items[].customer.address.city` | string |  |
| `items[].customer.address.country` | string |  |
| `items[].customer.address.region` | string |  |
| `items[].customer.address.zip_code` | string |  |
| `items[].customer.company_name` | string |  |
| `items[].customer.customer_type` | string |  |
| `items[].customer.email` | string |  |
| `items[].customer.full_name` | string |  |
| `items[].customer.name` | string |  |
| `items[].customer.phone` | string |  |
| `items[].customer.vat_number` | string |  |
| `items[].event_id` | string |  |
| `items[].experience_id` | string |  |
| `items[].id` | string |  |
| `items[].internal_note` | string |  |
| `items[].locale` | string |  |
| `items[].source` | string |  |
| `items[].status` | string |  |
| `items[].updated_at` | date |  |
| `next` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/bookings` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-bookings.md) for the provider-specific parameters and requirements.

