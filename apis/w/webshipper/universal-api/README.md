# <img src="https://images.mindcloud.co/apps/icons/id9t7am-qn4-logos_1774462588107.png" alt="Webshipper logo" width="28" height="28"> Webshipper: Universal API

Manage shipping, orders, rates, and returns in Webshipper

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webshipper/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webshipper.com
- **Vendor API docs:** https://docs.webshipper.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Order Channel Types](actions/list-order-channel-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webshipper/actions/list-order-channel-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipment Activities](actions/list-shipment-activities.md) | read |  |

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Carrier](actions/get-carrier.md) | read | Retrieves a carrier from Webshipper. |
| [List Carriers](actions/list-carriers.md) | read | Retrieves carriers from Webshipper. |

### Carrier Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Carrier Type](actions/get-carrier-type.md) | read | Retrieves a carrier type from Webshipper. |
| [List Carrier Types](actions/list-carrier-types.md) | read | Retrieves carrier types from Webshipper. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Webshipper. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Webshipper. |
| [List Order Documents](actions/list-order-documents.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipment Events](actions/list-shipment-events.md) | read |  |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | read | Retrieves a label from Webshipper. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Webshipper. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Webshipper. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Webshipper. |

### Order Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Channel](actions/get-order-channel.md) | read | Retrieves an order channel from Webshipper. |
| [List Order Channels](actions/list-order-channels.md) | read | Retrieves order channels from Webshipper. |

### Order Channel Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Channel Types](actions/list-order-channel-types.md) | read | Retrieves order channel types from Webshipper. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in Webshipper. |
| [Create Shipping Rate](actions/create-shipping-rate.md) | create | Creates a shipping rate in Webshipper. |
| [Delete Shipping Rate](actions/delete-shipping-rate.md) | delete | Deletes a shipping rate from Webshipper. |
| [Quote Carrier Services](actions/quote-carrier-services.md) | create | Creates a carrier service quote in Webshipper. |
| [Quote Order Channel Rates](actions/quote-order-channel-rates.md) | create | Creates an order channel rate quote in Webshipper. |
| [Update Order](actions/update-order.md) | update | Updates an order in Webshipper. |
| [Update Shipment](actions/update-shipment.md) | update |  |
| [Update Shipping Rate](actions/update-shipping-rate.md) | update | Updates a shipping rate in Webshipper. |

### Print Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Print Jobs](actions/list-order-print-jobs.md) | read |  |

### Printer Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Printer Clients](actions/list-printer-clients.md) | read | Retrieves printer clients from Webshipper. |

### Printer Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Printer Jobs](actions/list-printer-jobs.md) | read | Retrieves printer jobs from Webshipper. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create | Creates a report in Webshipper. |
| [Get Report](actions/get-report.md) | read | Retrieves a report from Webshipper. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Webshipper. |

### Return

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Returns](actions/list-order-returns.md) | read |  |

### Return Cause

| Action | Operation | Description |
| --- | --- | --- |
| [Create Return Cause](actions/create-return-cause.md) | create | Creates a return cause in Webshipper. |
| [Get Return Cause](actions/get-return-cause.md) | read | Retrieves a return cause from Webshipper. |
| [List Return Causes](actions/list-return-causes.md) | read | Retrieves return causes from Webshipper. |
| [Update Return Cause](actions/update-return-cause.md) | update | Updates a return cause in Webshipper. |

### Return Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Return Portal](actions/create-return-portal.md) | create | Creates a return portal in Webshipper. |
| [Get Return Portal](actions/get-return-portal.md) | read | Retrieves a return portal from Webshipper. |
| [List Return Portals](actions/list-return-portals.md) | read | Retrieves return portals from Webshipper. |
| [Update Return Portal](actions/update-return-portal.md) | update | Updates a return portal in Webshipper. |

### Return Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Return Shipments](actions/list-return-shipments.md) | read |  |

### Return Shipping Method

| Action | Operation | Description |
| --- | --- | --- |
| [Create Return Shipping Method](actions/create-return-shipping-method.md) | create | Creates a return shipping method in Webshipper. |
| [Get Return Shipping Method](actions/get-return-shipping-method.md) | read | Retrieves a return shipping method from Webshipper. |
| [List Return Shipping Methods](actions/list-return-shipping-methods.md) | read | Retrieves return shipping methods from Webshipper. |
| [Update Return Shipping Method](actions/update-return-shipping-method.md) | update | Updates a return shipping method in Webshipper. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create | Creates a shipment in Webshipper. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Webshipper. |
| [List Order Shipments](actions/list-order-shipments.md) | read |  |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Webshipper. |

### Shipping Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipping Rate](actions/get-shipping-rate.md) | read | Retrieves a shipping rate from Webshipper. |
| [List Shipping Rates](actions/list-shipping-rates.md) | read | Retrieves shipping rates from Webshipper. |

