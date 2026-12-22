# Campfire: Retrieve Chart Entity

Retrieves a chart entity from Campfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-chart-entity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-chart-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-chart-entity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The chart entity ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "address_1": "string",
      "address_2": "string",
      "business_category": "string",
      "business_type": "string",
      "city": "string",
      "country": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customer": 1,
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "disable_service_date": true,
      "elimination_entity": 1,
      "enable_mid_month_convention": true,
      "fiscal_year_day": 1,
      "fiscal_year_month": 1,
      "id": 1,
      "invoice_address": "string",
      "invoice_cc_emails": "ava@example.com",
      "invoice_display_settings": {},
      "invoice_email": "ava@example.com",
      "invoice_email_attachments": [
        {}
      ],
      "invoice_email_body": "ava@example.com",
      "invoice_email_subject": "ava@example.com",
      "invoice_message": "string",
      "invoice_name": "Ava Chen",
      "invoice_prefix": "string",
      "is_deleted": true,
      "last_modified_at": "2026-05-07T12:00:00.000Z",
      "lineage_array": [
        "string"
      ],
      "logo_url": "https://example.com",
      "mid_month_threshold": 1,
      "name": "Ava Chen",
      "parent": 1,
      "parent_name": "Ava Chen",
      "representative_name": "Ava Chen",
      "state": "string",
      "tax_identification_number": "string",
      "use_whole_month_accounting_for_prepaids": true,
      "zip_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `address_1` | string |  |
| `address_2` | string |  |
| `business_category` | string |  |
| `business_type` | string |  |
| `city` | string |  |
| `country` | string |  |
| `created_at` | date |  |
| `currency` | string |  |
| `customer` | number |  |
| `deleted_at` | date |  |
| `description` | string |  |
| `disable_service_date` | boolean |  |
| `elimination_entity` | number |  |
| `enable_mid_month_convention` | boolean |  |
| `fiscal_year_day` | number |  |
| `fiscal_year_month` | number |  |
| `id` | number |  |
| `invoice_address` | string |  |
| `invoice_cc_emails` | string |  |
| `invoice_display_settings` | object |  |
| `invoice_email` | string |  |
| `invoice_email_attachments` | array<object> |  |
| `invoice_email_body` | string |  |
| `invoice_email_subject` | string |  |
| `invoice_message` | string |  |
| `invoice_name` | string |  |
| `invoice_prefix` | string |  |
| `is_deleted` | boolean |  |
| `last_modified_at` | date |  |
| `lineage_array` | array<string> |  |
| `logo_url` | string |  |
| `mid_month_threshold` | number |  |
| `name` | string |  |
| `parent` | number |  |
| `parent_name` | string |  |
| `representative_name` | string |  |
| `state` | string |  |
| `tax_identification_number` | string |  |
| `use_whole_month_accounting_for_prepaids` | boolean |  |
| `zip_code` | string |  |

## Native endpoint

Through the native Campfire API, this operation is `GET /coa/api/entity/:id` (base URL `https://api.meetcampfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-chart-entity.md) for the provider-specific parameters and requirements.

