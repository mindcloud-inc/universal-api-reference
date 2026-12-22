# Productive.io: List Contact Entries

Retrieves contact entries from your Productive.io account.

```
POST https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-contact-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productive.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-contact-entries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-contact-entries/run', {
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
      "attributes": {
        "address": "string",
        "billingAddress": "string",
        "billingEmail": "ava@example.com",
        "city": "string",
        "contactableType": "string",
        "country": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "phone": "string",
        "state": "string",
        "type": "string",
        "vat": "string",
        "website": "string",
        "zipcode": "string"
      },
      "id": "string",
      "relationships": {
        "company": {
          "meta": {
            "included": true
          }
        },
        "invoice": {
          "meta": {
            "included": true
          }
        },
        "invoiceTemplate": {
          "meta": {
            "included": true
          }
        },
        "organization": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "person": {
          "meta": {
            "included": true
          }
        },
        "purchaseOrder": {
          "meta": {
            "included": true
          }
        },
        "subsidiary": {
          "meta": {
            "included": true
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.address` | string |  |
| `attributes.billingAddress` | string |  |
| `attributes.billingEmail` | string |  |
| `attributes.city` | string |  |
| `attributes.contactableType` | string |  |
| `attributes.country` | string |  |
| `attributes.email` | string |  |
| `attributes.name` | string |  |
| `attributes.phone` | string |  |
| `attributes.state` | string |  |
| `attributes.type` | string |  |
| `attributes.vat` | string |  |
| `attributes.website` | string |  |
| `attributes.zipcode` | string |  |
| `id` | string |  |
| `relationships.company.meta.included` | boolean |  |
| `relationships.invoice.meta.included` | boolean |  |
| `relationships.invoiceTemplate.meta.included` | boolean |  |
| `relationships.organization.data.id` | string |  |
| `relationships.organization.data.type` | string |  |
| `relationships.person.meta.included` | boolean |  |
| `relationships.purchaseOrder.meta.included` | boolean |  |
| `relationships.subsidiary.meta.included` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Productive.io API, this operation is `GET /contact_entries` (base URL `https://api.productive.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contact-entries.md) for the provider-specific parameters and requirements.

