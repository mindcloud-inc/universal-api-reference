# <img src="https://images.mindcloud.co/apps/icons/walmart_1782741049570.png" alt="Walmart logo" width="28" height="28"> Walmart: Universal API

Walmart through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/walmart/latest
- **Category:** Commerce
- **Actions:** 94
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seller.walmart.com/
- **Vendor API docs:** https://developer.walmart.com/us-marketplace/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Token Detail](actions/get-token-detail.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-token-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (94)

### Advertising

| Action | Operation | Description |
| --- | --- | --- |
| [Check Eligibility of Items](actions/check-eligibility-of-items.md) | read | Check whether an item from your catalog meets the required conditions for Search Engine Marketing ads. |
| [Create Campaign](actions/create-campaign.md) | create | This API allows you to create a new Campaign. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Permanently remove an existing Campaign from the system. |
| [Get Campaign Details](actions/get-campaign-details.md) | read | Retrieve detailed information about a specific Campaign. Provide the Campaign's unique ID in the request to fetch its attributes. |
| [Get Top Recommended Catalog Items](actions/get-top-recommended-catalog-items.md) | read | This API allows you to fetch a list of top recommended items from your catalog. |
| [Stop Campaign](actions/stop-campaign.md) | update | This API allows you to stop an active Campaign. |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Detail](actions/get-token-detail.md) | read | Returns OAuth token metadata and scopes granted by the seller to your application. Use this to verify whether a token is valid, when it… |
| [Token API - authorization_code](actions/token-api-authorization-code.md) | update |  |
| [Token API - client_credentials](actions/token-api-client-credentials.md) | create |  |
| [Token API - refresh_token](actions/token-api-refresh-token.md) | update |  |

### Feed Management

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Error Report](actions/get-feed-error-report.md) | read | Download a detailed error report for a submitted feed. |
| [Get Feed Item Status](actions/get-feed-item-status.md) | read | Returns the overall feed status and item-level ingestion details for the specified feed. |
| [List Feed Statuses](actions/list-feed-statuses.md) | read | Returns the feed statuses for all the specified Feed IDs. |

### Fulfillment Management

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Item Setup - WFS](actions/bulk-item-setup-wfs.md) | create | This API is used for converting existing Marketplace items to be WFS eligible. |
| [Cancel Inbound Shipment](actions/cancel-inbound-shipment.md) | delete | Cancel an inbound shipment order. |
| [Get Inbound Shipment Errors](actions/get-inbound-shipment-errors.md) | read | Retrieve a list of errors for an inbound shipment request. |
| [Get Inbound Shipment Items](actions/get-inbound-shipment-items.md) | read | Retrieve a list of inbound shipments with optional filters. |
| [List Inbound Shipments](actions/list-inbound-shipments.md) | read | Retrieve a list of inbound shipments with optional filters. |
| [Update Shipment Tracking](actions/update-shipment-tracking.md) | update | Enter Carrier and Tracking information for shipments. |

### Inventory Management

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Item Inventory Update](actions/bulk-item-inventory-update.md) | update | Upload a feed file to update inventory for multiple SKUs. |
| [Get Inventory](actions/get-inventory.md) | read | Retrieve the current inventory for a single SKU. |
| [Get Single Item Inventory by Ship Node](actions/get-single-item-inventory-by-ship-node.md) | read | Retrieve the current stock for one SKU at one or multiple ship nodes. |
| [Get WFS Inventory](actions/get-wfs-inventory.md) | read |  |
| [Get WFS Inventory (Legacy)](actions/get-wfs-inventory-legacy.md) | read |  |
| [List Inventory Levels](actions/list-inventory-levels.md) | read | Retrieve the inventory level for every SKU at every ship node. |
| [Update Inventory](actions/update-inventory.md) | update | Replace the stock level for one SKU. |

### Item Management

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Item Setup - Delete Items](actions/bulk-item-setup-delete-items.md) | create | Delete seller-fulfilled items from your catalog. |
| [Bulk Item Setup (multiple)](actions/bulk-item-setup-multiple.md) | create | Set up a new seller fulfilled item. |
| [Bulk Item Setup - Retire Items](actions/bulk-item-setup-retire-items.md) | update | Permanently retire a list of Items identified by their SKU. |
| [Bulk Item Setup - Seller Fulfilled](actions/bulk-item-setup-seller-fulfilled.md) | create | This API updates items in bulk (max: 10,000 items per request) |
| [Get Item](actions/get-item.md) | read | Retrieved detailed information about a specific item from the partner's catalog. |
| [Get Item Associations](actions/get-item-associations.md) | read | Retrieve Shipping Templates and Fulfillment Centers associated with your item SKUs. |
| [Get Item Count by Groups](actions/get-item-count-by-groups.md) | read | Retrieve the total number of items based on variant group information. |
| [Get Item Count by Status](actions/get-item-count-by-status.md) | read | Retrieve the total number of items filtered by a specific status. |
| [Get Spec](actions/get-spec.md) | read | Retrieve specifications for a specified Product Type or a set of Product Types. |
| [Get Taxonomy](actions/get-taxonomy.md) | read | Retrieve items taxonomy information. |
| [List Items](actions/list-items.md) | read | Retrieve all items from a partner’s catalog. |
| [Retire an Item](actions/retire-an-item.md) | delete | Permanently retire an item identified by its SKU. |
| [Search Seller Catalog](actions/search-seller-catalog.md) | read | Search your seller catalog with optional filters like Price, Listing Status, Rating etc. |
| [Search Walmart Catalog](actions/search-walmart-catalog.md) | read | Search the Walmart.com global product catalog by item keyword, UPC or GTIN. |

### Lag Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lag Time](actions/get-lag-time.md) | read | Rretrieve Lag Time for an item with a given SKU. |
| [Update Lag Time](actions/update-lag-time.md) | update | Update of lag time for items in bulk. |

### Notifications Management

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Create one or more webhook subscriptions for event notifications by selecting an event type, event version, resource name, and providing a… |
| [Delete Subscription](actions/delete-subscription.md) | delete | Delete an existing webhook subscription by ID. |
| [Get Event Types](actions/get-event-types.md) | read | Retrieve the list of event types and resource names available for subscription. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieve details of all webhook subscriptions you've created. |
| [Test Notification](actions/test-notification.md) | create | Send a test notification to a destination URL using a sample payload. |
| [Update Subscription](actions/update-subscription.md) | create | Update the details of a subscription. |

### Order Management

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Orders](actions/acknowledge-orders.md) | update | Acknowledge an entire order, including all of its order lines. |
| [Available Recon Report Dates](actions/available-recon-report-dates.md) | read | Retrieves details of all orders with optional search criteria. |
| [Cancel Order Lines](actions/cancel-order-lines.md) | update | Cancel one or more order lines for a specific `purchaseOrderId`. |
| [List Orders](actions/get-all-orders.md) | read | Retrieves details of all orders with optional search criteria. |
| [Get Order](actions/get-order.md) | read | Retrieves an order detail for a specific purchaseOrderId |
| [Get Recon Report](actions/get-recon-report.md) | read | Retrieves details of all orders with optional search criteria. |
| [List Released Orders](actions/list-released-orders.md) | read | Retrieves details of all orders with line items in the "created" status. |
| [Ship Order Lines](actions/ship-order-lines.md) | update | Marks specified order lines in a single purchase order as shipped. |

### Price & Promotion Management

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Price ( Legacy )](actions/bulk-update-price-legacy.md) | update | Updates prices in bulk. |
| [Bulk Update Price ( New )](actions/bulk-update-price-new.md) | update | Update the price section in bulk for multiple items. This is useful for implementing pricing strategies across your catalog, such as… |
| [Bulk Update Promotional Price](actions/bulk-update-promotional-price.md) | update | Create, update, or delete promotional prices for multiple SKUs. |
| [Get Promotional Prices](actions/get-promotional-prices.md) | read | Retrieves a list of promotional prices for a single SKU. |
| [List Price Incentive Items](actions/list-price-incentive-items.md) | read |  |

### Recon Report

| Action | Operation | Description |
| --- | --- | --- |
| [Check Settlement Report Request Status](actions/check-settlement-report-request-status.md) | read | Status values: RECEIVED, INPROGRESS, READY, ERROR. |
| [Create Report Request](actions/create-report-request.md) | create | Use this report to review detailed itemization of Walmart Fulfillment Services (WFS) and Multichannel Solutions (MCS) fees and credits for… |
| [Download Requested Settlement Report](actions/download-requested-settlement-report.md) | create |  |
| [Request a settlement report](actions/request-a-settlement-report.md) | create | Use this report to review detailed itemization of Walmart Fulfillment Services (WFS) and Multichannel Solutions (MCS) fees and credits for… |

### Returns Management

| Action | Operation | Description |
| --- | --- | --- |
| [List Returns](actions/list-returns.md) | read | Retrieve details for return orders that match the filter criteria. |
| [Refund Order Lines](actions/refund-order-lines.md) | update | Issue refunds for return orders. |

### Settings Management

| Action | Operation | Description |
| --- | --- | --- |
| [Create 3rd Party Fulfillment Center Association](actions/create3rd-party-fulfillment-center-association.md) | create | Associate a third party fulfillment center with Seller. |
| [Delete Shipping Template](actions/delete-shipping-template.md) | delete | Delete Existing Shipping Template. |
| [Get Account Settings](actions/get-account-settings.md) | read | https://developer.walmart.com/us-marketplace/reference/getaccountlevelsettings |
| [Get Fulfillment Center Coverages](actions/get-fulfillment-center-coverages.md) | read | This API provides the list of all fullfillment centers for the seller and their coverage areas defined by Walmart based on the address. |
| [Get Partner Configurations](actions/get-partner-configurations.md) | read | Retrieve partner configurations like Seller Account & feed throttling values |
| [Get Shipping Configurations](actions/get-shipping-configurations.md) | read | Retrieve shipping configurations like Lag Time. |
| [Get Shipping Template Activation Status](actions/get-shipping-template-activation-status.md) | read | Get the Activation Status of the Shipping Templates, which are set through Walmart Seller Center. |
| [Get Shipping Template Details](actions/get-shipping-template-details.md) | read | Get Shipping Template Details of CUSTOM, DEFAULT & 3PL-specific templates. |
| [List Carrier Methods](actions/list-carrier-methods.md) | read | Gets the available carrier methods |
| [List Fulfillment Centers](actions/list-fulfillment-centers.md) | read | Provides a list of all the fulfillment centers |
| [List Shipping Templates](actions/list-shipping-templates.md) | read | Get all the shipping templates for a Seller. |
| [List 3PL Providers](actions/list3-pl-providers.md) | read | Get a list of all third party fulfillment providers. |

### Ship With Walmart

| Action | Operation | Description |
| --- | --- | --- |
| [Discard Label](actions/discard-label.md) | delete | Mark a generated label as discarded. |
| [Download Label](actions/download-label.md) | read | Retrieve the label for a carrier & tracking number combination. Returns PDF or PNG formatted label. |
| [Get Label Details](actions/get-label-details.md) | read | Retrieves all label details generated for a purchase order id. |
| [Get Supported Carrier Package Types](actions/get-supported-carrier-package-types.md) | read | Retrieves supported package types for a selected carrier. |
| [List Supported Carriers](actions/list-supported-carriers.md) | read | Retrieves all carriers supported by Ship With Walmart. |

### Simplified Shipping Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Simplified Shipping Settings](actions/get-simplified-shipping-settings.md) | read | Fetch the Simplified Shipping Settings for a seller account and FC level configurations. |

### Simulations

| Action | Operation | Description |
| --- | --- | --- |
| [List Items - Simulation](actions/list-items-simulation.md) | read | Retrieve all items from a partner’s catalog in the Dynamic Sandbox. |
| [Simulate Order Delivery](actions/simulate-order-delivery.md) | update | This request updates an order with delivery information in the Marketplace dynamic sandbox. |
| [Simulate Return](actions/simulate-return.md) | update | Simulates the return creation for a given customer order and line item. |
| [Bulk Order Setup - Simulation](actions/simulations-bulk-setup.md) | create | Simulations: On-click API that does item setup and order setup for sellers in the Marketplace dynamic sandbox. |

### Utilities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Taxonomy by Spec](actions/get-taxonomy-by-spec.md) | read | Retrieve a list of all Categories and Sub-categories that are available on Walmart.com for the Item spec version you specify. |
| [Get Walmart API Status](actions/get-walmart-api-status.md) | read | Get all marketplace Apis status. |
| [List Categories](actions/list-categories.md) | read | Retrieve a list of categories for a specific department. |
| [List Departments](actions/list-departments.md) | read | Get a list of departments. |

### Walmart+

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Item Enrollment for Walmart+](actions/bulk-item-enrollment-for-walmart-plus.md) | update | Manage item participation in the Walmart+ program. |

