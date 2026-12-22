# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-20-as-11_1776695421011.png" alt="Dachser logo" width="28" height="28"> Dachser: Universal API

Connect to DACHSER's REST/JSON logistics APIs for transport orders, shipment tracking, proofs of delivery, freight costs, labels, routing, SSCCs, warehouse delivery documents, delivery order statuses, incoming goods documents, and stock.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dachser/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dachser.com/
- **Vendor API docs:** https://api-portal.dachser.com/bi.b2b.portal/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Stock](actions/get-stock.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-stock/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Charges

| Action | Operation | Description |
| --- | --- | --- |
| [Get Freight Costs](actions/get-freight-costs.md) | read | Retrieves freight costs for a consignment from Dachser. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Download Transfer Lists](actions/download-transfer-lists.md) | read | Downloads transfer lists for a specific date from Dachser. |
| [Get Delivery Notes](actions/get-delivery-notes.md) | read | Retrieves delivery notes from Dachser by reference or date. |
| [Get Incoming Goods Documents](actions/get-incoming-goods-documents.md) | read | Retrieves incoming goods documents from Dachser. |
| [Get Proofs Of Delivery](actions/get-proofs-of-delivery.md) | read | Retrieves proofs of delivery from Dachser. |
| [Get Transport Order Labels](actions/get-transport-order-labels.md) | read | Retrieves labels for an existing transport order in Dachser. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock](actions/get-stock.md) | read | Retrieves stock records from Dachser by article or warehouse. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Labels](actions/create-labels.md) | create | Creates shipping labels for a shipment in Dachser. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transport Order](actions/create-transport-order.md) | create | Creates a new transport order in Dachser. |
| [Delete Transport Order](actions/delete-transport-order.md) | delete | Deletes an existing transport order from Dachser. |
| [Get Delivery Order Status](actions/get-delivery-order-status.md) | read | Retrieves delivery order status from Dachser. |
| [List Transport Orders](actions/list-transport-orders.md) | read | Retrieves transport orders from Dachser within a date range. |
| [List Transport Orders By Basket](actions/list-transport-orders-by-basket.md) | read | Retrieves transport orders from a specific Dachser basket. |
| [Send Transport Order](actions/send-transport-order.md) | update | Sends an existing transport order to Dachser TMS. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quotation](actions/create-quotation.md) | create | Creates a new quotation in Dachser. |

### Routing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Routing](actions/get-routing.md) | read | Retrieves routing details for a destination from Dachser. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment History](actions/get-shipment-history.md) | read | Retrieves shipment history details from Dachser. |
| [Get Shipment Status](actions/get-shipment-status.md) | read | Retrieves shipment status details from Dachser. |

### Sscc Codes

| Action | Operation | Description |
| --- | --- | --- |
| [Create SSCC Codes](actions/create-sscc-codes.md) | create | Creates SSCC codes for shipments in Dachser. |

