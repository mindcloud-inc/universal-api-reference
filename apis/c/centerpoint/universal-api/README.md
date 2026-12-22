# <img src="https://images.mindcloud.co/apps/icons/cropped-centerpoint-favicon_1768252732718.png" alt="Centerpoint logo" width="28" height="28"> Centerpoint: Universal API

Centerpoint through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/centerpoint/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 66
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.centerpointconnect.com/
- **Vendor API docs:** https://api-portal.centerpointconnect.io/portal/catalogue-products/centerpoint-api-1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Properties](actions/list-properties.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (66)

### Budget Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Budget Entries](actions/list-budget-entries.md) | read |  |

### Budget Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Budget Type](actions/get-budget-type.md) | read |  |
| [List Budget Types](actions/list-budget-types.md) | read |  |

### Building

| Action | Operation | Description |
| --- | --- | --- |
| [Get Building](actions/get-building.md) | read |  |

### Building Division

| Action | Operation | Description |
| --- | --- | --- |
| [Get Building Division](actions/get-building-division.md) | read |  |

### Building Outline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Building Outline](actions/get-building-outline.md) | read |  |

### Building Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Building Photo](actions/get-building-photo.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Update Company](actions/update-company.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company](actions/get-single-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Cost Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cost Code](actions/get-cost-code.md) | read |  |
| [List Cost Codes](actions/list-cost-codes.md) | read |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read |  |
| [List Files](actions/list-files.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create |  |
| [Create File Upload](actions/create-file-upload.md) | create |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Productions With Domain Production Only](actions/list-productions-with-domain-production-only.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |

### Material

| Action | Operation | Description |
| --- | --- | --- |
| [Get Material](actions/get-material.md) | read |  |
| [List Materials](actions/list-materials.md) | read |  |

### Model File

| Action | Operation | Description |
| --- | --- | --- |
| [List Model Files](actions/list-model-files.md) | read |  |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create |  |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |

### Product Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Template](actions/get-product-template.md) | read |  |
| [List Product Templates](actions/list-product-templates.md) | read |  |

### Product Template Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Template Tags](actions/list-product-template-tags.md) | read |  |

### Production

| Action | Operation | Description |
| --- | --- | --- |
| [Get Production](actions/get-single-production.md) | read |  |
| [List Productions](actions/list-productions.md) | read |  |

### Production Day

| Action | Operation | Description |
| --- | --- | --- |
| [Get Production Day](actions/get-production-day.md) | read |  |
| [List Production Days](actions/list-production-days.md) | read |  |

### Production Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Production Item](actions/get-production-item.md) | read |  |
| [List Production Items](actions/list-production-items.md) | read |  |

### Production Material

| Action | Operation | Description |
| --- | --- | --- |
| [List Production Materials](actions/list-production-materials.md) | read |  |
| [List Production Materials by Production](actions/list-production-materials-by-production.md) | read |  |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property](actions/create-property.md) | create |  |
| [Get Property](actions/get-single-property.md) | read |  |
| [List Properties](actions/list-properties.md) | read |  |
| [Update Property](actions/update-property.md) | update |  |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Production Purchase Orders](actions/list-production-purchase-orders.md) | read |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | read |  |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read |  |
| [List Services](actions/list-services.md) | read |  |

### Service Agreement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Agreement](actions/get-service-agreement.md) | read |  |
| [List Service Agreements](actions/list-service-agreements.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |

### Tax Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Code](actions/get-tax-code.md) | read |  |
| [List Tax Codes](actions/list-tax-codes.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create |  |

### Warranty

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warranty](actions/get-warranty.md) | read |  |
| [List Warranties](actions/list-warranties.md) | read |  |

### Work Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Work Time Entry](actions/get-work-time-entry.md) | read |  |
| [List Work Time Entries](actions/list-work-time-entries.md) | read |  |

