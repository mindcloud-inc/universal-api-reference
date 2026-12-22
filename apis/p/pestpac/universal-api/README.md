# <img src="https://images.mindcloud.co/apps/icons/image-56_1768253248612.png" alt="PestPac logo" width="28" height="28"> PestPac: Universal API

PestPac through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pestpac/latest
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://developer.workwave.com/documentation#pestpac

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [CompanySetup](actions/company-setup.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pestpac/actions/company-setup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create |  |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Log](actions/get-activity-log.md) | read |  |

### Bill To

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill](actions/get-bill.md) | read |  |

### Company Setup

| Action | Operation | Description |
| --- | --- | --- |
| [CompanySetup](actions/company-setup.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Contacts by Location Id](actions/list-contacts-by-location-id.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [UserDefFields](actions/user-def-fields.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Get Documents by Location ID](actions/get-documents-by-location-id.md) | read |  |
| [Update Document](actions/update-document.md) | update |  |
| [Upload Document](actions/upload-document.md) | update |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoices](actions/get-invoices.md) | read |  |
| [Get Test](actions/get-test.md) | read |  |
| [List Invoices by ID](actions/list-invoices-by-id.md) | read |  |
| [List Unpaid Invoices by Location Id](actions/list-unpaid-invoices-by-location-id.md) | read |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Leads](actions/leads.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [Get Locations](actions/get-locations.md) | read |  |
| [List Location IDs](actions/list-location-i-ds.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookups](actions/lookups.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create |  |
| [Get Payment History By BillToId](actions/get-payment-history-by-bill-to-id.md) | read |  |
| [Get Payments](actions/get-payments.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedules](actions/list-schedules.md) | read |  |

### Service Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Orders](actions/get-orders.md) | read |  |
| [Get Service Order Attributes](actions/get-service-order-attributes.md) | read |  |
| [Get Service Orders by id](actions/get-service-orders-by-id.md) | read |  |
| [List Service Orders](actions/list-service-orders.md) | read |  |
| [List Service Orders by Location ID](actions/list-service-orders-by-location-id.md) | read |  |

### Service Setup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Setups](actions/get-service-setups.md) | read |  |
| [List Service Setups by Location ID](actions/list-service-setups-by-location-id.md) | read |  |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Get Services](actions/get-services.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Update Webhook](actions/update-webhook.md) | update |  |
| [Get Webhooks](actions/web-hooks.md) | read |  |

