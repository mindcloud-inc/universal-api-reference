# <img src="https://images.mindcloud.co/apps/icons/amazon-1_1768252959060.png" alt="Amazon Seller logo" width="28" height="28"> Amazon Seller: Universal API

Manage Amazon listings, inventory, orders, and shipments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/amazonSeller/latest
- **Category:** Commerce
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://developer-docs.amazon.com/sp-api/reference/welcome-to-api-references

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Marketplace Participations](actions/get-marketplace-participations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-marketplace-participations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (38)

### Catalog Items

| Action | Operation | Description |
| --- | --- | --- |
| [Search Catalog Items by Identifier](actions/search-catalog-items-by-identifier.md) | read | Finds catalog items in Amazon Seller by identifier. |

### Feeds

| Action | Operation | Description |
| --- | --- | --- |
| [Download FBM Report Document (Presigned URL)](actions/download-fbm-report-document-presigned-url.md) | read | Downloads an FBM report document from Amazon Seller. |

### Financial Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Financial Events by Order ID](actions/list-financial-events-by-order-id.md) | read | Retrieves financial events for an Amazon Seller order. |

### Fulfillment By Amazon

| Action | Operation | Description |
| --- | --- | --- |
| [Get FBA Inventory Summaries (AFN only)](actions/get-inventory-summaries.md) | read | Retrieves AFN inventory summaries from Amazon Seller. |

### Fulfillment Inbound

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill of Lading](actions/get-bill-of-lading.md) | read | Retrieves a shipment bill of lading from Amazon Seller. |
| [Get Inbound Plan](actions/get-inbound-plan.md) | read | Retrieves an inbound plan from Amazon Seller. |
| [Get Labels](actions/get-labels.md) | read | Retrieves inbound shipment labels from Amazon Seller. |
| [List Shipment Items](actions/get-shipment-items.md) | read | Retrieves inbound shipment items from Amazon Seller. |
| [Get Shipment Items by ID](actions/get-shipment-items-by-id.md) | read | Retrieves items from an Amazon Seller inbound shipment. |
| [List Inbound Plans](actions/list-inbound-plans.md) | read | Retrieves inbound plans from Amazon Seller. |
| [List Shipments](actions/list-inbound-shipments.md) | read | Retrieves inbound shipments from Amazon Seller. |
| [Update LTL Shipment Tracking Details](actions/update-ltl-shipment-tracking-details.md) | update | Updates LTL shipment tracking details in Amazon Seller. |
| [Update SPD Shipment Tracking Details](actions/update-spd-shipment-tracking-details.md) | update | Updates SPD shipment tracking details in Amazon Seller. |

### Listings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Listings Item](actions/get-listings-item.md) | read | Retrieves a listings item from Amazon Seller. |
| [Patch Listings Item](actions/patch-listings-item.md) | update | Updates an existing listings item in Amazon Seller. |
| [Search Listings Items](actions/search-listings-items.md) | read | Finds listings items in Amazon Seller. |

### Merchant Fulfillment Network

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Shipment](actions/cancel-shipment.md) | delete | Cancels a merchant fulfillment shipment in Amazon Seller. |
| [Create Shipment](actions/create-shipment.md) | create | Creates a merchant fulfillment shipment in Amazon Seller. |
| [Get Eligible Shipment Services](actions/get-eligible-shipment-services.md) | create | Retrieves eligible shipping service offers from Amazon Seller. |
| [Get Shipment ( MFN )](actions/get-shipment-mfn.md) | read | Retrieves a merchant fulfillment shipment from Amazon Seller. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Shipment](actions/confirm-shipment.md) | update | Updates shipment confirmation for an Amazon Seller order. |
| [Get Order Address](actions/get-order-address.md) | read | Retrieves an order shipping address from Amazon Seller. |
| [Get Order Buyer Info](actions/get-order-buyer-info.md) | read | Retrieves buyer information for an Amazon Seller order. |
| [Get Order Regulated Info](actions/get-order-regulated-info.md) | read | Retrieves regulated information for an Amazon Seller order. |
| [Get Order](actions/get-order-v2026.md) | read | Retrieves an order from Amazon Seller. |
| [Search Orders](actions/search-orders-v2026.md) | read | Finds orders in Amazon Seller by creation or update time. |
| [Update Shipment Status](actions/update-shipment-status.md) | update | Updates shipment status for an Amazon Seller order. |
| [Update Verification Status](actions/update-verification-status.md) | update | Updates regulated order verification status in Amazon Seller. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create FBM Listings Inventory Report](actions/create-fbm-listings-inventory-report.md) | create | Creates an FBM listings inventory report in Amazon Seller. |
| [Create Fulfillment Order](actions/create-fulfillment-order.md) | create | Creates a fulfillment order in Amazon Seller. |
| [Get FBM Report Document](actions/get-fbm-report-document.md) | read | Retrieves FBM report document details from Amazon Seller. |
| [Get FBM Report Status](actions/get-fbm-report-status.md) | read | Retrieves FBM report details from Amazon Seller. |
| [Get Fulfillment Preview](actions/get-fulfillment-preview.md) | create | Retrieves fulfillment order previews from Amazon Seller. |
| [List Settlement Report List](actions/list-settlement-report-list.md) | read | Retrieves Settlement reports from Amazon Seller. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves finance transactions from Amazon Seller. |

### Sales

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Metrics](actions/get-order-metrics.md) | read | Retrieves order metrics from Amazon Seller. |

### Sellers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves seller account and marketplace details from Amazon Seller. |
| [Get Marketplace Participations](actions/get-marketplace-participations.md) | read | Retrieves marketplace participations from Amazon Seller. |

