# <img src="https://images.mindcloud.co/apps/icons/download_1776711033851.png" alt="InflatableOffice logo" width="28" height="28"> InflatableOffice: Universal API

Manage rentals, customers, leads, workers, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/inflatableOffice/latest
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://inflatableoffice.com
- **Vendor API docs:** https://rental.software/support/knowledge-base/articles/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (33)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from InflatableOffice. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories By Location](actions/list-categories-by-location.md) | read | Retrieves categories for a location from InflatableOffice. |
| [List Categories By WordPress Sync](actions/list-categories-by-word-press-sync.md) | read | Retrieves categories for a WordPress sync from InflatableOffice. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from InflatableOffice. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in InflatableOffice. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from InflatableOffice. |
| [List Detailed Customers](actions/list-detailed-customers.md) | read | Retrieves customers with detailed fields from InflatableOffice. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in InflatableOffice. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rental](actions/get-rental.md) | read | Retrieves a rental from InflatableOffice. |
| [Get Rental With Price Details](actions/get-rental-with-price-details.md) | read | Retrieves a rental with price details from InflatableOffice. |
| [List Rentals](actions/list-rentals.md) | read | Retrieves rentals from InflatableOffice. |
| [List Rentals By Category](actions/list-rentals-by-category.md) | read | Retrieves rentals by category from InflatableOffice. |
| [List Rentals With Price Details](actions/list-rentals-with-price-details.md) | read | Retrieves rentals with price details from InflatableOffice. |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Journal Entry](actions/create-journal-entry.md) | create | Creates a new journal entry in InflatableOffice. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in InflatableOffice. |
| [Get Detailed Lead](actions/get-detailed-lead.md) | read | Retrieves a lead with detailed fields from InflatableOffice. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from InflatableOffice. |
| [List Detailed Leads](actions/list-detailed-leads.md) | read | Retrieves leads with detailed fields from InflatableOffice. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from InflatableOffice. |
| [List Leads By Saved Filter](actions/list-leads-by-saved-filter.md) | read | Retrieves leads by saved filter from InflatableOffice. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in InflatableOffice. |

### Mms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send MMS](actions/send-mms.md) | create | Sends an MMS message from InflatableOffice. |

### Packing List Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Packing List For Lead](actions/get-packing-list-for-lead.md) | read | Retrieves packing list items for a lead from InflatableOffice. |

### Packing List Item Status History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Packing List Item Status History](actions/get-packing-list-item-status-history.md) | read | Retrieves packing list item status history from InflatableOffice. |

### Packing List Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Packing List Statuses](actions/get-packing-list-statuses.md) | read | Retrieves packing list statuses from InflatableOffice. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a payment in InflatableOffice. |

### Rental

| Action | Operation | Description |
| --- | --- | --- |
| [List Rentals For Quote Page / Brand](actions/list-rentals-for-quote-page-brand.md) | read | Retrieves rentals for a quote page brand from InflatableOffice. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message from InflatableOffice. |

### Sms Message Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Update SMS Callback Tracking Variant](actions/update-sms-callback-tracking-variant.md) | create | Sends a text message with callback tracking from InflatableOffice. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in InflatableOffice. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves vehicles from InflatableOffice. |

### Worker

| Action | Operation | Description |
| --- | --- | --- |
| [Get Worker](actions/get-worker.md) | read | Retrieves a worker from InflatableOffice. |
| [List Workers](actions/list-workers.md) | read | Retrieves workers from InflatableOffice. |

