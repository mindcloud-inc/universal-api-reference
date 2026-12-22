# <img src="https://images.mindcloud.co/apps/icons/synchroteam_1775243676462.png" alt="Synchroteam logo" width="28" height="28"> Synchroteam: Universal API

Synchroteam is a field service management (FSM) platform. This app integrates with the Synchroteam API to manage jobs, customers, sites, equipment, parts, invoices, and users.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/synchroteam/latest
- **Category:** Support / Field Service
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.synchroteam.com
- **Vendor API docs:** https://api.synchroteam.com/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Search Activities](actions/search-activities.md) | read | Finds activities in Synchroteam using supported search filters. |

### Activity Type

| Action | Operation | Description |
| --- | --- | --- |
| [Search Activity Types](actions/search-activity-types.md) | read | Finds activity types in Synchroteam using supported search filters. |
| [Send Activity Type](actions/send-activity-type.md) | update | Creates or updates an activity type in Synchroteam. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Send Attachment](actions/send-attachment.md) | create | Creates an attachment in Synchroteam for a job or customer. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Synchroteam by supported identifier. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Synchroteam, optionally filtered by change date. |
| [Send Customer](actions/send-customer.md) | update | Creates or updates a customer in Synchroteam. |

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Equipment](actions/get-equipment.md) | read | Retrieves equipment from Synchroteam by supported identifier. |
| [Send Equipment](actions/send-equipment.md) | update | Creates or updates equipment in Synchroteam. |

### Inventory Quantity

| Action | Operation | Description |
| --- | --- | --- |
| [Initialize Quantities](actions/initialize-quantities.md) | update | Initializes part quantities in Synchroteam stock depots. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices and Quotations](actions/list-invoices-and-quotations.md) | read | Retrieves invoices and quotations from Synchroteam using supported filters. |
| [Send Invoice or Quotation](actions/send-invoice-or-quotation.md) | update | Creates or updates an invoice or quotation in Synchroteam. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Job](actions/cancel-job.md) | update | Cancels a job in Synchroteam by supported identifier. |
| [Get Job Detail](actions/get-job-detail.md) | read | Retrieves a job from Synchroteam by supported identifier. |
| [Search Jobs](actions/search-jobs.md) | read | Finds jobs in Synchroteam using supported search filters. |
| [Send Job](actions/send-job.md) | update | Creates or updates a job in Synchroteam. |
| [Validate Job](actions/validate-job.md) | update | Validates a job in Synchroteam by supported identifier. |

### Job Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Photos](actions/get-job-photos.md) | read | Retrieves photos for a job from Synchroteam. |

### Part

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part Detail](actions/get-part-detail.md) | read | Retrieves a part from Synchroteam by supported identifier. |
| [Send Part](actions/send-part.md) | update | Creates or updates a part in Synchroteam. |
| [Update Parts Pricing](actions/update-parts-pricing.md) | update | Updates pricing for parts in Synchroteam. |

### Shared Block

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Blocks](actions/list-shared-blocks.md) | read | Retrieves a list of shared blocks from Synchroteam. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Synchroteam by supported identifier. |
| [List Sites by Customer ID](actions/list-sites-by-customer-id.md) | read | Retrieves sites from Synchroteam for a specific customer ID. |
| [Send Site](actions/send-site.md) | update | Creates or updates a site in Synchroteam. |

### Stock Request

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Replenishment](actions/complete-replenishment.md) | update | Completes a replenishment request in Synchroteam. |
| [Search Replenishment Requests](actions/search-replenishment-requests.md) | read | Finds replenishment requests in Synchroteam using supported filters. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Detail](actions/get-user-detail.md) | read | Retrieves a user from Synchroteam by supported identifier. |
| [Search Users](actions/search-users.md) | read | Finds users in Synchroteam using supported search filters. |
| [Send User](actions/send-user.md) | update | Creates or updates a user in Synchroteam. |

