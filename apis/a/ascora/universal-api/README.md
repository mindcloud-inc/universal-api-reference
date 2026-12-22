# <img src="https://images.mindcloud.co/apps/icons/ascora_1774385046446.png" alt="Ascora logo" width="28" height="28"> Ascora: Universal API

Ascora: Manage leads, quotes, jobs, inventory, invoicing, and reporting

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ascora/latest
- **Category:** Support / Field Service
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ascora.com.au
- **Vendor API docs:** https://support.ascora.com.au/display/AS/API+Endpoints

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Labour Roles](actions/list-labour-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/list-labour-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Contact](actions/upsert-contact.md) | create | Creates or updates a contact in Ascora. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Ascora. |

### Enquiry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Enquiry](actions/create-enquiry.md) | create | Creates a new enquiry in Ascora. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoices To Send](actions/get-invoices-to-send.md) | read | Retrieves customer invoices ready to send from Ascora. |
| [Mark Invoices Sent](actions/mark-invoices-sent.md) | update | Marks invoices as sent in Ascora. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in Ascora. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Ascora. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from Ascora. |

### Labour Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Labour Roles](actions/list-labour-roles.md) | read | Retrieves available labour roles from Ascora. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Quote Sections](actions/add-quote-sections.md) | update | Adds sections to a quote in Ascora. |
| [Clear Quote Items](actions/clear-quote-items.md) | update | Clears items from a quote in Ascora. |
| [Delete Quote Or Section](actions/delete-quote-or-section.md) | delete | Deletes a quote or quote section from Ascora. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Ascora. |
| [Get Quote](actions/get-quote.md) | read | Retrieves a quote from Ascora. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Ascora. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Ascora. |
| [List Contacts For Customer](actions/list-contacts-for-customer.md) | read | Retrieves contacts for a customer from Ascora. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Ascora. |
| [List Kits](actions/list-kits.md) | read | Retrieves kits from Ascora. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves quotes from Ascora. |
| [List Supplies](actions/list-supplies.md) | read | Retrieves supplies from Ascora. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Ascora. |
| [Update Quote Status](actions/update-quote-status.md) | update | Updates the status of a quote in Ascora. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in Ascora. |
| [Get Payments To Send](actions/get-payments-to-send.md) | read | Retrieves payments ready to send from Ascora. |
| [Mark Payments Sent](actions/mark-payments-sent.md) | update | Marks payments as sent in Ascora. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Add Kits To Quote](actions/add-kits-to-quote.md) | update | Adds kits to a quote in Ascora. |
| [Add Labour To Quote](actions/add-labour-to-quote.md) | update | Adds labour items to a quote in Ascora. |
| [Add Supplies To Quote](actions/add-supplies-to-quote.md) | update | Adds supplies to a quote in Ascora. |
| [Add Write-Ins To Quote](actions/add-write-ins-to-quote.md) | update | Adds write-ins to a quote in Ascora. |
| [Create Full Section-Based Quote](actions/create-full-section-based-quote.md) | create | Creates a new section-based quote in Ascora. |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in Ascora. |
| [Create Quote With Items](actions/create-quote-with-items.md) | create | Creates a new quote with items in Ascora. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create | Creates a new supplier in Ascora. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Ascora. |
| [Update Supplier](actions/update-supplier.md) | update | Updates an existing supplier in Ascora. |

### Supplier Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier Invoice](actions/create-supplier-invoice.md) | create | Creates a new supplier invoice in Ascora. |
| [Get Supplier Invoice](actions/get-supplier-invoice.md) | read | Retrieves a supplier invoice from Ascora. |
| [List Supplier Invoices](actions/list-supplier-invoices.md) | read | Retrieves supplier invoices from Ascora. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a new webhook subscription in Ascora. |

