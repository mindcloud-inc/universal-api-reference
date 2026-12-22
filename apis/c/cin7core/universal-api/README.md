# <img src="https://images.mindcloud.co/apps/icons/cin7core-icon_1782393034829.webp" alt="Cin7 Core logo" width="28" height="28"> Cin7 Core: Universal API

Cin7 Core Inventory API is part of Cin7 Core Inventory web application at https://inventory.dearsystems.com

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cin7core/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cin7.com/solutions/core/
- **Vendor API docs:** https://dearinventory.docs.apiary.io/#

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Sale](actions/get-sale.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/get-sale/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ID": "string"
  }
}'
```

## Actions (15)

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Carrier](actions/create-carrier.md) | create |  |
| [List Carriers](actions/list-carriers.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read |  |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale](actions/get-sale.md) | read |  |
| [Get Sale Attachment](actions/get-sale-attachments.md) | read |  |
| [List Sales](actions/list-sales.md) | read |  |

### Sale Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale Fulfillment](actions/get-sale-fulfillment.md) | read |  |

### Sale Fulfillment Pack

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale Fulfillment Pack](actions/create-sale-fulfillment-pack.md) | create |  |
| [Get Sale Fulfillment Pack](actions/get-sale-fulfillment-pack.md) | read |  |
| [Update Sale Fulfillment Pack](actions/update-sale-fulfillment-pack.md) | update |  |

### Sale Fulfillment Pick

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale Fulfillment Pick](actions/create-sale-fulfillment-pick.md) | create |  |

### Sale Fulfillment Ship

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale Fulfillment Ship](actions/create-sale-fulfillment-ship.md) | create |  |
| [Get Sale Fulfillment Ship](actions/get-sale-fulfillment-ship.md) | read |  |
| [Update Sale Fulfillment Ship](actions/update-sale-fulfillment-ship.md) | update |  |

### Sale Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale Order](actions/get-sale-order.md) | read |  |

