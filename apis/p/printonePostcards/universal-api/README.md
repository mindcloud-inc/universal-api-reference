# <img src="https://images.mindcloud.co/apps/icons/printone-postcards_1774973397616.png" alt="Print.one Postcards logo" width="28" height="28"> Print.one Postcards: Universal API

Send, personalize, and manage postcards

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/printonePostcards/latest
- **Category:** Marketing
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://print.one
- **Vendor API docs:** https://api.print.one/docs/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Company](actions/get-my-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-my-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch](actions/create-batch.md) | create | Creates a new batch in Print.one Postcards. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a batch from Print.one Postcards. |
| [Get Batch Stats](actions/get-batch-stats.md) | read | Retrieves batch statistics from Print.one Postcards. |
| [List Batches](actions/list-batches.md) | read | Retrieves batches from Print.one Postcards. |
| [Update Batch](actions/update-batch.md) | update | Updates an existing batch in Print.one Postcards. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Batch](actions/archive-batch.md) | delete | Archives an existing batch in Print.one Postcards. |
| [Cancel Batch](actions/cancel-batch.md) | delete | Cancels an existing batch in Print.one Postcards. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Company](actions/get-my-company.md) | read | Retrieves your company details from Print.one Postcards. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Countries](actions/list-supported-countries.md) | read | Retrieves supported countries from Print.one Postcards. |

### Custom File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Custom File](actions/delete-custom-file.md) | delete | Deletes an existing custom file from Print.one Postcards. |
| [Download Custom File](actions/download-custom-file.md) | read | Downloads a custom file from Print.one Postcards. |
| [List Custom Files](actions/list-custom-files.md) | read | Retrieves custom files from Print.one Postcards. |
| [Upload Custom File](actions/upload-custom-file.md) | create | Uploads a custom file to Print.one Postcards. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Add Orders To Batch](actions/add-orders-to-batch.md) | create | Adds orders to a batch in Print.one Postcards. |
| [Cancel Order](actions/cancel-order.md) | delete | Cancels an existing order in Print.one Postcards. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Print.one Postcards. |
| [Get Batch Order](actions/get-batch-order.md) | read | Retrieves a batch order from Print.one Postcards. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Print.one Postcards. |
| [List Batch Orders](actions/list-batch-orders.md) | read | Retrieves batch orders from Print.one Postcards. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Print.one Postcards. |

### Order Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Preview](actions/get-order-preview.md) | read | Retrieves an order PDF preview from Print.one Postcards. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch CSV Import](actions/cancel-batch-csv-import.md) | delete | Cancels a batch CSV import in Print.one Postcards. |
| [Cancel Batch Order](actions/cancel-batch-order.md) | delete | Cancels a batch order in Print.one Postcards. |
| [Get Batch CSV Import Details](actions/get-batch-csv-import-details.md) | read | Retrieves batch CSV import details from Print.one Postcards. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Print.one Postcards. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Print.one Postcards. |
| [Duplicate Template](actions/duplicate-template.md) | create | Creates a duplicate template in Print.one Postcards. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Print.one Postcards. |
| [List Template Versions](actions/list-template-versions.md) | read | Retrieves template versions from Print.one Postcards. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Print.one Postcards. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Print.one Postcards. |

### Template Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Preview](actions/create-template-preview.md) | create | Creates a new template preview in Print.one Postcards. |
| [Get Template Preview](actions/get-template-preview.md) | read | Retrieves a template preview from Print.one Postcards. |
| [Get Template Preview Details](actions/get-template-preview-details.md) | read | Retrieves template preview details from Print.one Postcards. |

