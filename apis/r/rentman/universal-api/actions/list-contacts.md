# Rentman: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contacts/run', {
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
      "accounting_code": "string",
      "admin_contactperson": "string",
      "bank_account": "string",
      "bic": "string",
      "code": "string",
      "commerce_code": "string",
      "contact_warning": "string",
      "country": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "custom": {},
      "default_person": "string",
      "discount_crew": 1,
      "discount_rental": 1,
      "discount_sale": 1,
      "discount_subrent": 1,
      "discount_total": 1,
      "discount_transport": 1,
      "displayname": "Ava Chen",
      "distance": 1,
      "email_1": "ava@example.com",
      "email_2": "ava@example.com",
      "ext_name_line": "Ava Chen",
      "firstname": "Ava",
      "fiscal_code": "string",
      "folder": "string",
      "gender": "string",
      "id": 1,
      "image": "string",
      "invoice_city": "string",
      "invoice_country": "string",
      "invoice_district": "string",
      "invoice_extra_address_line": "string",
      "invoice_number": "string",
      "invoice_postalcode": "string",
      "invoice_state": "string",
      "invoice_street": "string",
      "invoice_unit_number": "string",
      "latitude": 1,
      "longitude": 1,
      "mailing_city": "string",
      "mailing_country": "string",
      "mailing_district": "string",
      "mailing_extra_address_line": "string",
      "mailing_number": "string",
      "mailing_postalcode": "string",
      "mailing_state": "string",
      "mailing_street": "string",
      "mailing_unit_number": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "phone_1": "string",
      "phone_2": "string",
      "projectnote": "string",
      "projectnote_title": "string",
      "purchase_number": "string",
      "surfix": "string",
      "surname": "Ava Chen",
      "tags": "string",
      "travel_time": 1,
      "type": "string",
      "updateHash": "string",
      "VAT_code": "string",
      "vendor_accounting_code": "string",
      "visit_city": "string",
      "visit_district": "string",
      "visit_extra_address_line": "string",
      "visit_number": "string",
      "visit_postalcode": "string",
      "visit_state": "string",
      "visit_street": "string",
      "visit_unit_number": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounting_code` | string |  |
| `admin_contactperson` | string |  |
| `bank_account` | string |  |
| `bic` | string |  |
| `code` | string |  |
| `commerce_code` | string |  |
| `contact_warning` | string |  |
| `country` | string |  |
| `created` | date |  |
| `creator` | string |  |
| `custom` | object |  |
| `default_person` | string |  |
| `discount_crew` | number |  |
| `discount_rental` | number |  |
| `discount_sale` | number |  |
| `discount_subrent` | number |  |
| `discount_total` | number |  |
| `discount_transport` | number |  |
| `displayname` | string |  |
| `distance` | number |  |
| `email_1` | string |  |
| `email_2` | string |  |
| `ext_name_line` | string |  |
| `firstname` | string |  |
| `fiscal_code` | string |  |
| `folder` | string |  |
| `gender` | string |  |
| `id` | number |  |
| `image` | string |  |
| `invoice_city` | string |  |
| `invoice_country` | string |  |
| `invoice_district` | string |  |
| `invoice_extra_address_line` | string |  |
| `invoice_number` | string |  |
| `invoice_postalcode` | string |  |
| `invoice_state` | string |  |
| `invoice_street` | string |  |
| `invoice_unit_number` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `mailing_city` | string |  |
| `mailing_country` | string |  |
| `mailing_district` | string |  |
| `mailing_extra_address_line` | string |  |
| `mailing_number` | string |  |
| `mailing_postalcode` | string |  |
| `mailing_state` | string |  |
| `mailing_street` | string |  |
| `mailing_unit_number` | string |  |
| `modified` | date |  |
| `name` | string |  |
| `phone_1` | string |  |
| `phone_2` | string |  |
| `projectnote` | string |  |
| `projectnote_title` | string |  |
| `purchase_number` | string |  |
| `surfix` | string |  |
| `surname` | string |  |
| `tags` | string |  |
| `travel_time` | number |  |
| `type` | string |  |
| `updateHash` | string |  |
| `VAT_code` | string |  |
| `vendor_accounting_code` | string |  |
| `visit_city` | string |  |
| `visit_district` | string |  |
| `visit_extra_address_line` | string |  |
| `visit_number` | string |  |
| `visit_postalcode` | string |  |
| `visit_state` | string |  |
| `visit_street` | string |  |
| `visit_unit_number` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /contacts` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

