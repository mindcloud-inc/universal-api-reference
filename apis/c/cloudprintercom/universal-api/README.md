# <img src="https://images.mindcloud.co/apps/icons/cloudprintercom_1774908099930.png" alt="Cloudprinter.com logo" width="28" height="28"> Cloudprinter.com: Universal API

Quote, place, track, and cancel print orders with Cloudprinter.com, and browse products and shipping options through the Cloudprinter Core API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudprintercom/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cloudprinter.com/
- **Vendor API docs:** https://docs.cloudprinter.com/client/cloudprinter-core-api-v1-0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Add Order](actions/add-order.md) | create | Creates an order in Cloudprinter.com. |
| [Cancel Order](actions/cancel-order.md) | update | Cancels an order in Cloudprinter.com. |
| [Get Order Info](actions/get-order-info.md) | read | Retrieves order details from Cloudprinter.com. |
| [Get Order Log](actions/get-order-log.md) | read | Retrieves an order log from Cloudprinter.com. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Cloudprinter.com. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Info](actions/get-product-info.md) | read | Retrieves product details from Cloudprinter.com. |
| [List Products](actions/list-products.md) | read | Retrieves products from Cloudprinter.com. |

### Request For Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Quote](actions/get-order-quote.md) | read | Retrieves an order quote from Cloudprinter.com. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Countries](actions/list-shipping-countries.md) | read | Retrieves shipping countries from Cloudprinter.com. |
| [List Shipping Levels](actions/list-shipping-levels.md) | read | Retrieves shipping levels from Cloudprinter.com. |
| [List Shipping States](actions/list-shipping-states.md) | read | Retrieves shipping states from Cloudprinter.com. |

