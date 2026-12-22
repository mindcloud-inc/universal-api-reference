# <img src="https://images.mindcloud.co/apps/icons/u-on_1776461100467.png" alt="U-ON logo" width="28" height="28"> U-ON: Universal API

CRM for travel agencies, tour operators, and travel networks, with endpoints for tourists, leads, requests, payments, services, reminders, managers, directories, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uON/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://u-on.travel/
- **Vendor API docs:** https://api.u-on.travel/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill](actions/get-bill.md) | read | Retrieves a bill record from U-ON. |
| [List Bills](actions/list-bills.md) | read | Retrieves bill records stored in U-ON. |

### City

| Action | Operation | Description |
| --- | --- | --- |
| [List Cities](actions/list-cities.md) | read | Retrieves city records for a country in U-ON. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves company records stored in U-ON. |

### Company Office

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Offices](actions/list-company-offices.md) | read | Retrieves company office records stored in U-ON. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves country records available in U-ON. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currency records available in U-ON. |

### Hotel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hotel](actions/get-hotel.md) | read | Retrieves a hotel record from U-ON. |
| [List Hotels](actions/list-hotels.md) | read | Retrieves hotel records stored in U-ON. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead record from U-ON. |
| [List Leads](actions/list-leads.md) | read | Retrieves lead records stored in U-ON. |
| [List Leads by Client](actions/list-leads-by-client.md) | read | Retrieves lead records for a U-ON client. |
| [List Updated Leads](actions/list-updated-leads.md) | read | Retrieves leads updated in U-ON within a date range. |
| [Search Leads](actions/search-leads.md) | read | Finds leads in U-ON by search criteria. |

### Lead Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Statuses](actions/list-lead-statuses.md) | read | Retrieves lead status records from U-ON. |

### Manager

| Action | Operation | Description |
| --- | --- | --- |
| [Get Manager](actions/get-manager.md) | read | Retrieves a manager record from U-ON. |
| [List Managers](actions/list-managers.md) | read | Retrieves manager records stored in U-ON. |
| [List Managers by Office](actions/list-managers-by-office.md) | read | Retrieves manager records for a U-ON office. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment record from U-ON. |
| [List Payments](actions/list-payments.md) | read | Retrieves payment records from U-ON within a date range. |

### Payment Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Statuses](actions/list-payment-statuses.md) | read | Retrieves payment status records from U-ON. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request](actions/get-request.md) | read | Retrieves a request record from U-ON. |
| [List Closed Requests](actions/list-closed-requests.md) | read | Retrieves closed requests in U-ON within a date range. |
| [List Requests](actions/list-requests.md) | read | Retrieves request records stored in U-ON. |
| [List Requests by Client](actions/list-requests-by-client.md) | read | Retrieves request records for a U-ON client. |
| [List Requests by Tourist](actions/list-requests-by-tourist.md) | read | Retrieves request records for a U-ON tourist. |
| [List Updated Requests](actions/list-updated-requests.md) | read | Retrieves requests updated in U-ON within a date range. |
| [Search Requests](actions/search-requests.md) | read | Finds requests in U-ON by search criteria. |

### Request Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Request Statuses](actions/list-request-statuses.md) | read | Retrieves request status records from U-ON. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Search Services](actions/search-services.md) | read | Finds services in U-ON by search criteria. |

### Service Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Types](actions/list-service-types.md) | read | Retrieves service type records from U-ON. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves source records available in U-ON. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier record from U-ON. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves supplier records stored in U-ON. |

### Tourist

| Action | Operation | Description |
| --- | --- | --- |
| [Find Tourist by Phone](actions/find-tourist-by-phone.md) | read | Finds a tourist in U-ON by phone number. |
| [Get Tourist](actions/get-tourist.md) | read | Retrieves a tourist record from U-ON. |
| [List Tourists](actions/list-tourists.md) | read | Retrieves tourist records stored in U-ON. |
| [List Updated Tourists](actions/list-updated-tourists.md) | read | Retrieves tourists updated in U-ON within a date range. |
| [Search Tourists](actions/search-tourists.md) | read | Finds tourists in U-ON by search criteria. |

### Travel Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Travel Types](actions/list-travel-types.md) | read | Retrieves travel type records from U-ON. |

